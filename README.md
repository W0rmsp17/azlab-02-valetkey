# Valet key pattern on Azure, with no storage keys

A small, working example of the **valet key pattern**: an Azure Function checks the caller, then hands back a short-lived, read-only link to one file in a private blob container. The client downloads straight from Storage; the function never touches the file.

The twist: the link is a **user delegation SAS**, signed with a temporary key lent to the function's **managed identity**. Storage account keys are switched off entirely, so there is no long-lived secret anywhere in the design.

Built as a hands-on learning lab. Every failure hit along the way is documented below, because the failures are where most of the learning is.

## How it works

```
Client ──(1) GET /api/get-download-link?code=<function key>&file=<blob>──▶ Function App
                                                                              │
                                (2) token for Storage, as the identity ◀──────┤  Microsoft Entra ID
                                (3) user delegation key ◀─────────────────────┤  Storage account
                                (4) sign a read-only SAS (15 minutes)         │
Client ◀──────────────────────── (5) JSON { url, expires } ───────────────────┘
Client ──(6) GET <blob URL>?<SAS>─────────────────────────────────────────────▶ Storage account
```

### The three hops on every call

1. **Identity → token.** The code asks the Function App's built-in identity endpoint for a token for Storage, as the user-assigned managed identity. `AZURE_CLIENT_ID` says which identity, because an app can carry several. No permissions are checked yet.
2. **Token → signing key.** The code shows the token to Storage and asks for a temporary *user delegation key*. Storage checks the token is genuine, then checks the identity is allowed to ask for a key (**Storage Blob Delegator**).
3. **Key → signed link.** The function signs the SAS itself (read only, short expiry) and returns the URL. Storage only checks the signature when the link is opened, and a link can never do more than its signer is allowed to (**Storage Blob Data Reader**).

## Deploy it yourself

### 1. Azure resources

- **Storage account for the files:** blob storage, with **storage account key access disabled**, **anonymous blob access disabled**, minimum TLS 1.2, and "Default to Microsoft Entra authorization in the portal" ticked. Public network access stays on, because the client's browser downloads directly from Storage. Create a private container (for example `files`) and upload a test file; an image is handy because it opens in the browser.
- **Function App:** Flex Consumption, Python. Let it create its own separate host storage account, and choose managed identity for its storage and Application Insights connections.
- **User-assigned managed identity**, attached to the Function App. Use a fresh one for this app rather than reusing one that already holds other permissions.

### 2. Role assignments

| Who | Role | Scope | Why |
| --- | --- | --- | --- |
| The function's managed identity | Storage Blob Delegator | Storage account | Lets it request a user delegation key |
| The function's managed identity | Storage Blob Data Reader | Storage account or the container | A SAS inherits its signer's rights; the link needs read |
| You | Storage Blob Data Contributor | Storage account | Only to upload test files in the portal; not part of the runtime flow |

### 3. App settings on the Function App

| Setting | Value |
| --- | --- |
| `FILES_ACCOUNT_URL` | `https://<storage-account>.blob.core.windows.net` |
| `FILES_CONTAINER` | Your container name, for example `files` |
| `AZURE_CLIENT_ID` | The managed identity's **client ID** (its Overview page; not the principal ID or resource ID) |

### 4. Deployment

Fork or copy this repo, then connect it in the Function App's **Deployment Center** with basic authentication disabled. Azure writes a GitHub Actions workflow that signs in with **OIDC** (a federated credential, no stored secret) and stores the client, tenant and subscription IDs as repository secrets. The workflow in this repo is the one Azure generated for the original lab; let Azure generate your own, then add:

```yaml
remote-build: true
```

under `with:` on the `Azure/functions-action` step, so Azure installs `requirements.txt` during deployment.

### 5. Call it

```
https://<function-app-host>/api/get-download-link?code=<function key>&file=<blob name>
```

Use the **default function key** (it unlocks one function; host and master keys unlock more). One `?` before the first parameter, `&` before each one after. In a terminal, wrap the URL in quotes so the shell doesn't read `&` as "run in background".

## What broke along the way

| Symptom | Cause | Fix |
| --- | --- | --- |
| Listing or uploading in the container failed, even as subscription Owner | Owner is a control plane role; reading and writing files is data plane | Storage Blob Data Contributor for yourself |
| The storage account's "Shared access signature" page couldn't generate a SAS | That page makes an *account* SAS, signed with the account key, which is off | Use a user delegation SAS |
| First deploy: function didn't appear | `host.json` missing from the repo | Add `{"version": "2.0"}` as `host.json` |
| Function failed to load: module not found | Packages weren't installed during deployment | `remote-build: true` in the workflow |
| 401 from the function | A second `?` in the URL turned the function key into garbage | Use `&` between parameters |
| 500: DefaultAzureCredential couldn't get a token | The app has only a user-assigned identity, and the code didn't know which one | `AZURE_CLIENT_ID` app setting |
| 500: `AuthorizationPermissionMismatch` | The identity wasn't allowed to request a delegation key | Storage Blob Delegator |
| A link was returned, but it needed read access to work | A SAS can't grant more than its signer has | Storage Blob Data Reader |

Tips: the **Invocations** tab shows "Success" even when the code caught an error and returned a 500, so open the run to read its logs. On Flex Consumption, log stream can be quiet; Application Insights > Logs with this query finds errors fast:

```kusto
traces
| where severityLevel >= 3
| order by timestamp desc
```

## Why a user delegation SAS instead of an account-key SAS

- An account key never expires and can sign anything in the account.
- Killing one leaked account-key link means rotating the key, which breaks every other link and app using it.
- Account-key activity shows in logs only as "someone with the key".
- A user delegation key is lent to one identity, expires on its own (7 days at most), shows in the logs who asked for it, and can be revoked without touching anything else.

## SAS in one paragraph

**The link is the key.** Storage doesn't ask who opened it; whoever holds the link gets in until it expires, and it carries the signer's rights, not the opener's. So the function is the bouncer: decide who's allowed *before* handing a link out (in a real app, put sign-in in front of the function and check the caller may have that file). After that, limit the damage: short expiry, read only, one file, optionally locked to an IP range. If you need to know who opens a file every single time, use Entra sign-in instead of a SAS.

## Clean-up

Delete the resource group. If you reused an existing Application Insights resource, it lives elsewhere. Renew the function key if it was ever shared.
