# azlab-02-valetkey

Azure lab 2: the **valet key pattern** with a **user delegation SAS**.

An HTTP-triggered Azure Function hands back a short-lived, read-only link to one file in a private blob container. The client downloads straight from Storage; the function never touches the file. The link is signed with a key lent to the function's managed identity, so **no storage account keys are used anywhere**.

## Architecture

```
Client ──(1) GET /api/get-download-link?code=<function key>&file=<blob>──▶ Function App (azlab-02-func)
                                                                              │
                                     (2) token for Storage, as the UAMI ◀─────┤  Entra ID
                                     (3) user delegation key ◀────────────────┤  Storage (azlab02storage)
                                     (4) sign read-only SAS (15 min)          │
Client ◀──────────────────────────── (5) JSON { url, expires } ───────────────┘
Client ──(6) GET <blob URL>?<SAS>──────────────────────────────────────────────▶ Storage (azlab02storage)
```

## Azure resources

| Resource | Name | Notes |
| --- | --- | --- |
| Resource group | `azlab-02-valetkey` | Delete it to clean up everything |
| Storage account (files) | `azlab02storage` | Blob, Standard LRS, hot tier. Key access **off**, anonymous access **off**, TLS 1.2, Entra authorization as portal default, copy scope same tenant, soft delete 7 days. Private container `files` |
| Function App | `azlab-02-func` | Flex Consumption, Python. Own separate host storage, reached with managed identity |
| User-assigned managed identity | `azlab02-func-uami` | Dedicated to this lab, not reused from lab 1 |

## Role assignments

| Who | Role | Scope | Why |
| --- | --- | --- | --- |
| `azlab02-func-uami` | Storage Blob Delegator | Storage account | Lets the identity request a user delegation key |
| `azlab02-func-uami` | Storage Blob Data Reader | Storage account (or the `files` container) | A SAS can never grant more than its signer has; the link needs read |
| You | Storage Blob Data Contributor | Storage account | Only for uploading test files in the portal; not part of the runtime flow |

## App settings

| Setting | Value |
| --- | --- |
| `FILES_ACCOUNT_URL` | `https://azlab02storage.blob.core.windows.net` |
| `FILES_CONTAINER` | `files` |
| `AZURE_CLIENT_ID` | Client ID of `azlab02-func-uami` (from its Overview page) |

## Deployment

Pushing to `main` runs `.github/workflows/main_azlab-02-func.yml`, which signs in to Azure with **OIDC** (no stored secret) and deploys the app. `remote-build: true` on the deploy step makes Azure install `requirements.txt` during deployment.

## Calling it

```
https://<function-app-host>/api/get-download-link?code=<function key>&file=<blob name>
```

One `?` before the first parameter, `&` before each one after. In a terminal, wrap the URL in quotes so the shell doesn't treat `&` as "run in background".

## The three hops on every call

1. **Identity → token.** The code asks the Function App's local identity endpoint for a token for Storage, as the UAMI. `AZURE_CLIENT_ID` says which identity, because an app can carry several user-assigned ones. No roles are checked yet.
2. **Token → signing key.** The code shows the token to Storage and asks for a temporary user delegation key. Storage checks the token is genuine, then checks the identity's role. Storage Blob Delegator allows it.
3. **Key → signed link.** The function signs the SAS itself (read only, short expiry) and returns the URL. Storage only checks the signature when the link is opened, and the link can't do more than the UAMI is allowed to.

## What broke along the way

| Symptom | Cause | Fix |
| --- | --- | --- |
| Listing or uploading in the container failed as Owner | Owner is control plane; files are data plane | Storage Blob Data Contributor for yourself |
| Account SAS page couldn't generate a SAS | Account SAS is signed with the account key, which is off | Use a user delegation SAS |
| 401 from the function | Second `?` in the URL broke the function key | Use `&` between parameters |
| 500: DefaultAzureCredential couldn't get a token | App has only a user-assigned identity and the code didn't know which one | `AZURE_CLIENT_ID` app setting |
| 500: `AuthorizationPermissionMismatch` | Identity had no right to request a delegation key | Storage Blob Delegator |
| Link returned but needed read to work | A SAS inherits the signer's rights | Storage Blob Data Reader |

## Why not account-key SAS

An account key never expires and can sign anything in the account. Killing one leaked link means rotating the key, which breaks every other link and app using it, and the logs only say "someone with the key". A user delegation key is lent to one identity, expires on its own (7 days at most), shows in the logs who asked, and can be revoked without touching anything else.

## Clean-up

Delete the `azlab-02-valetkey` resource group. If you reused lab 1's Application Insights, that lives in lab 1's resource group. Renew the function key if it was ever shared.
