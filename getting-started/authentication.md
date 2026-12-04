# Authentication & Credentials

> **Common to both flows.** This page applies to the [Redeem Flow](../redeem-flow/index.md) (web games in the Sbarter app) and the [In-App Flow](../in-app-flow/index.md) (your own app with account linking).

The Sbarter integration uses different authentication schemes depending on which party initiates the call.

## Environments

Sbarter runs three environments. Each has its own API host, its own identity provider and its own credentials: a token issued in one environment is refused by the others, and the API key you issue to Sbarter is also set per environment.

| Environment | Sbarter API base URL | Token URL |
| --- | --- | --- |
| Development | `https://partners.dev.sbarter.com/<slug>` | `https://keycloak.dev.sbarter.com/realms/studio_investor/protocol/openid-connect/token` |
| Staging | `https://partners.test.sbarter.com/<slug>` | `https://keycloak.test.sbarter.com/realms/studio_investor/protocol/openid-connect/token` |
| Production | `https://partners.sbarter.com/<slug>` | `https://id.sbarter.com/realms/studio_investor/protocol/openid-connect/token` |

The `<slug>` is your studio's short name, given by Sbarter at onboarding (for example `acme`). Every Sbarter API path is appended to it: `https://partners.sbarter.com/acme/v1/linking/status`.

Each of your games is registered against your studio with a `providerGameId`, the id you send for that game in every call. It is set by Sbarter, not taken from the game name shown in the Studio Web Portal; ask Sbarter for it. An id that is not registered is refused.

## Obtaining API Credentials

Video Game Studios obtain and manage their API credentials through the **Sbarter Studio Web Portal**.

Access to the portal must first be requested and approved by Sbarter. Once access is granted, an authorised studio representative can generate the OAuth 2.0 credentials required to connect the studio's backend to the Sbarter API.

### Step 1. Obtain Studio Web Portal access

Request access to the **Sbarter Studio Web Portal** through your Sbarter integration contact.

Once your studio has been approved and access provisioned, sign in using your assigned account.

### Step 2. Open API Credentials

From the Studio Web Portal's main navigation, click the **key icon**, labelled **API Credentials**.

If your studio has not generated credentials, the page displays a **Create Credentials** button.

![API Credentials before creation](../images/ScreenshotAPICredentials.png)

### Step 3. Create credentials

Click **Create Credentials**.

The Studio Web Portal generates:

| Credential | Description |
|---|---|
| `client_id` | Unique identifier for your studio's API integration |
| `client_secret` | Confidential secret used to obtain OAuth 2.0 access tokens |

### Step 4. Save your client secret

**Important: The client secret is displayed only once.**

Copy the secret and store it securely before closing the confirmation dialog.

![Client secret confirmation](../images/ClientSecret.png)

If the secret is lost, you must rotate it to generate a replacement.

Never commit client secrets to source control, embed them in mobile applications or expose them in browser-side JavaScript.

### Step 5. Obtain an access token

Use the generated `client_id` and `client_secret` with the OAuth 2.0 Client Credentials grant to request an access token.

See the **Obtain Access Token (Client Credentials)** operation in the [Sbarter API Reference](/server).

Use the returned bearer token when calling protected Sbarter API endpoints.

### Step 6. Check the connection

Call `GET /v1/auth/check` once with the new token, and again after every rotation. It changes nothing; it only confirms that the token, your studio, your slug and the Sbarter gateway are all in place.

```bash
curl -i "https://partners.test.sbarter.com/<slug>/v1/auth/check" \
  -H "Authorization: Bearer <access_token>" \
  -H "User-Agent: <studio>-backend/1.0"
```

| Status | Meaning |
| --- | --- |
| `204 No Content` | Everything is in place; the next calls will be accepted |
| `401 Unauthorized` | Token missing, expired, or issued by another environment's identity provider |
| `403 Forbidden` | The token belongs to another studio, or the `User-Agent` header is missing (HTML body) |
| `404 Not Found` | Unknown slug |
| `503 Service Unavailable` | Your studio is not onboarded on this environment yet; contact Sbarter |

## Managing API Credentials

Once credentials exist, the Studio Web Portal displays their status and management controls.

![Studio Web Portal showing active API credentials and management actions](../images/savedcredentials.png)

### Rotate Secret

Click **Rotate Secret** to generate a replacement client secret.

**The previous secret stops working immediately.**

Store the replacement securely and update your backend configuration.

### Revoke Credentials

Click **Revoke** to invalidate the credentials.

Revocation prevents further access-token requests using those credentials. The treatment of previously issued access tokens depends on the token validation and revocation policy.

Only authorised studio administrators should perform credential rotation or revocation.

## Security Recommendations

- Use the credentials only in secure, server-side applications.
- Store client secrets in a secret manager.
- Never share credentials between studios.
- Restrict access to authorised technical personnel.
- Rotate credentials immediately if compromise is suspected.
- Use the appropriate credentials and endpoints for each environment.

## Game studio calling Sbarter

Authorised studio users generate `client_id` and `client_secret` in the Studio Web Portal. Obtain a bearer access token using the OAuth 2.0 client credentials grant and include it on protected Sbarter API calls:

```http
Authorization: Bearer <access_token>
```

The published token route is:

```http
POST /realms/studio_investor/protocol/openid-connect/token
Content-Type: application/x-www-form-urlencoded
User-Agent: <studio>-backend/1.0
```

Request body:

```text
grant_type=client_credentials&client_id=<client_id>&client_secret=<client_secret>
```

Example:

```bash
curl -X POST "https://<keycloak-host>/realms/studio_investor/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "User-Agent: <studio>-backend/1.0" \
  -d "grant_type=client_credentials&client_id=<client_id>&client_secret=<client_secret>"
```

Use the token URL of the selected environment from the [Environments](#environments) table. Never include real client secrets in documentation, logs or source control.

### Required request headers

| Header | Required | Value |
| --- | --- | --- |
| `Content-Type` | Yes, on the token request | `application/x-www-form-urlencoded` |
| `User-Agent` | Yes, on every request to Sbarter | Any non-empty value identifying your client, e.g. `<studio>-backend/1.0` |
| `Authorization` | Yes, on protected API calls | `Bearer <access_token>`. Not sent on the token request |

Requests without a `User-Agent` header, or with an empty one, are rejected at the Sbarter network edge with `403 Forbidden` and an HTML body, before they reach the token endpoint or the API. Most HTTP clients (curl, Postman, Go, Python, Java, Node.js) send `User-Agent` by default; set it explicitly if your client strips default headers.

Other headers your HTTP client adds automatically (`Host`, `Content-Length`, `Accept`, `Accept-Encoding`, `Connection`) are not required by Sbarter.

Find the detailed documentation of this request here: 
[Obtain Access Token (Client Credentials)](../server/oauth-2.0-client-credentials/obtainclientcredentialstoken)


## OAuth scopes

| Scope | Flow | Purpose |
| --- | --- | --- |
| `webhook.write` | Both | Submit contest results (`POST /v1/webhooks/game-studio/match-result`) |
| `linking.deeplink.write` | In-app; Both for challenge links | Generate linking deep links (`POST /v1/linking/deeplink/generate`) and challenge-creation deep links (`POST /v1/challenges/deeplink/generate`) |
| `linking.read` | In-app | Query linking status (`POST /v1/linking/status`) |
| `linking.write` | In-app | Submit in-app linking decisions (`POST /v1/linking/in-app/{requestId}`) |
| No scope, any valid token of your studio | Both; Redeem for the redeem call | `POST /v1/game-launches/redeem` (redeem flow), `GET /v1/auth/check`, `GET /v1/games`, `GET /v1/games/{gameUUID}/settings`, `GET /v1/challenges`, `GET /v1/challenges/types` |

Ask only for the scopes of your flow: a redeem-flow studio needs only `webhook.write` (the redeem call takes any valid token of your studio); an in-app-flow studio needs the linking scopes and `webhook.write`.

Scopes are assigned individually. Inspect the `scope` claim on the issued token instead of assuming every scope is present.

## Sbarter calling the game studio

The published Game Studio API uses the `X-API-Key` request header:

```http
X-API-Key: <studio-issued-api-key>
```

The studio issues this credential for Sbarter's server-to-server calls: session registration and challenge notifications (both flows), player provisioning (redeem flow) and in-app linking confirmation (in-app flow).

### How Sbarter calls your API

| Rule | Behaviour |
| --- | --- |
| Request | Always `POST` with `Content-Type: application/json` and `X-API-Key` holding the key you issued for this environment |
| Timeout | Sbarter waits up to **10 seconds** |
| Any `2xx` | Delivered. The response body is not read, except where an operation defines one |
| `4xx` | Your API refused that request (bad input, unknown account or game) |
| `5xx`, `429` or timeout | Your API is treated as unavailable |
| `401` / `403` | Treated as a configuration problem on Sbarter's side (wrong key), not as a player error |

### Sandbox and live mode

Sbarter's calls to your studio go to one of two places, set once per studio:

| Mode | Where Sbarter's calls go |
| --- | --- |
| **Sandbox** (default) | Sbarter's own simulator plays your studio: it answers the in-app linking and session calls and posts results back, so you can exercise the Sbarter API end to end before your own Game Studio API exists. |
| **Live** | Your Game Studio API, at the base URL and with the API key you entered for this environment in the **Studio Web Portal**. Sbarter forwards them to your adapter; the key is never shown again or logged. |

Switching to live without both a base URL and an API key is refused (`467`, `errorCode` `VGP0002`). The mode only affects Sbarter → studio calls; your calls to the Sbarter API work the same in both modes.

## Credential handling

- Use TLS for all API interactions.
- Keep credentials in a secret-management system rather than in application code or Markdown files.
- Cache the access token and request a new token before `expires_in` elapses. Client Credentials tokens do not use refresh tokens; avoid requesting a token for every API call.
- Limit credential access to the intended environment and integration.
- Avoid including tokens, secrets or raw personal data in logs.
- Use the development or staging environment, in sandbox mode first, before production.

## Common authentication errors

| HTTP status | Meaning / action |
| --- | --- |
| `400 invalid_request` on the token request | Body not sent as `application/x-www-form-urlencoded`, or a form parameter is missing |
| `401 invalid_client` on the token request | Unknown `client_id`, or credentials used against the wrong environment |
| `401 unauthorized_client` on the token request | Wrong, empty, rotated or revoked `client_secret` |
| `401 Unauthorized` | Missing, expired or invalid credential, or a token from another environment; obtain a valid token or verify API key |
| `403 Forbidden` with an HTML body | `User-Agent` header missing or empty; see [Required request headers](#required-request-headers) |
| Any other `403 Forbidden` | Token belongs to another studio or does not provide the required scope |
| `404 Not Found` on `GET /v1/auth/check` | Unknown slug |
| `503 Service Unavailable` | Your studio is not onboarded on this environment yet, or a Sbarter service is temporarily unavailable; retry later |
| `429 Too Many Requests` | Back off according to the receiving API's rate limits, where applicable |

JSON error bodies carry a fixed `error` text per status; rely on the HTTP status and, for `467`, on `errorCode`, never on the text. See [Errors and retries](../operations/index.md#errors-and-retries).

See the individual operations in **API Reference** for the definitive supported response codes and security requirements.
