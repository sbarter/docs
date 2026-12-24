---
pageClass: sb-wide
aside: false
---

# In-App Flow: Linking, Matches and Results

Your own app or PC game: account linking (from the Sbarter app or from your game), challenges, match registration and results. Shared pieces (credentials, results basics, errors) are on the [overview](./index.md). Not your flow? See the [redeem flow](./redeem-flow.md).

```mermaid
flowchart TD
  O1(["Onboarding"]) --> O2["Studio Web Portal: base URL + API key,<br/>client credentials with linking and webhook scopes"]
  O2 --> O3["GET /v1/auth/check → 200"]

  O3 --> K0{"Where does the player start linking?"}
  K0 -- "in the Sbarter app" --> K1["Sbarter → you<br/>POST /v1/sbarter/gamer/validate/in-app"]
  K1 --> K2["Player confirms inside your game"]
  K2 --> K3["Your backend → Sbarter<br/>POST /v1/linking/in-app/{requestId}<br/>accepted, rejected or expired"]
  K0 -- "in your game" --> K4["Your backend → Sbarter<br/>POST /v1/linking/deeplink/generate"]
  K4 --> K5["Player opens the deep link,<br/>signs in to Sbarter, account linked"]
  K3 --> K6["Account linked"]
  K5 --> K6

  K6 --> C0(["Player creates or accepts a challenge"])
  C0 --> C1["Sbarter → you<br/>POST /v1/challenge/creation, /invite,<br/>/acceptance, /await-opponent"]
  C1 --> C2["Sbarter → you<br/>POST /v1/session<br/>players, expiresAt, webhookUrl"]
  C2 --> C3["Players play in your game"]
  C3 --> C4["Your backend → Sbarter<br/>POST webhookUrl: match result"]
  C4 --> C5{"Answer"}
  C5 -- "202" --> C6["Settled; Sbarter → you<br/>POST /v1/challenge/completion"]
  C5 -- "409 GI0029" --> C7["A different result was accepted first,<br/>do not retry"]
  C5 -- "5xx" --> C8["Retry the same body"]
  C8 --> C4
```

Details: [In-app flow](/in-app-flow/index.md), [Account Linking](/guides/account-linking.md), [1v1 Challenge Integration](/guides/one-v-one.md), [Game Results & Reconciliation](/guides/game-results.md), and the [In-App Linking Flow](/level-3-in-app-linking-flow.html) and [Deep Link Flow](/level-3-deeplink-flow.html) pages.

## Endpoint map

### Your backend → Sbarter

Host `https://partners.<env>.sbarter.com/<slug>`, bearer token from the client credentials grant.

| Endpoint | Scope | Flow | When |
| --- | --- | --- | --- |
| `POST /realms/studio_investor/protocol/openid-connect/token` (token URL) | — | Both | Get a token; reuse it until it expires |
| [`GET /v1/auth/check`](/server) | any | Both | After setup and after every credential rotation |
| [`POST /v1/webhooks/game-studio/match-result`](/server/webhook/postmatchresultwebhook) | `webhook.write` | Both | A match ended (send it to the `webhookUrl` of the session) |
| `POST /v1/linking/in-app/{requestId}` | `linking.write` | In-app | The player answered an in-app linking request |
| `POST /v1/linking/deeplink/generate` | `linking.deeplink.write` | In-app | Link a player from inside your game |
| `POST /v1/challenges/deeplink/generate` | `linking.deeplink.write` | Both | Open challenge creation in the app, prefilled |
| `POST /v1/linking/status` | `linking.read` | In-app | Check whether one of your accounts is linked |
| `GET /v1/games`, `GET /v1/games/{gameUUID}/settings` | any | Both | Your games and their challenge settings |
| `GET /v1/challenges/types`, `GET /v1/challenges` | any | Both | Challenge types and active challenges in your games |

### Sbarter → your backend

Your base URL from the Studio Web Portal, header `X-API-Key`.

| Endpoint | Flow | When |
| --- | --- | --- |
| [`POST /v1/session`](/client/session/paths/~1v1~1session/post) | Both | Both players are ready; register the match |
| `POST /v1/sbarter/gamer/validate/in-app` | In-app | A player starts linking in the Sbarter app |
| `POST /v1/sbarter/gamer/profile` | In-app | Read the linked player's profile snapshot |
| `POST /v1/challenge/creation`, `/invite`, `/acceptance`, `/await-opponent`, `/completion` | Both | Challenge lifecycle events, for your information |
