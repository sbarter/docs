---
pageClass: sb-wide
aside: false
---

# Flowcharts

How every Level 3 endpoint fits together: who calls whom, in which order, and what happens when a call is refused. The contracts themselves are in the [Sbarter API](/server) (your backend calls Sbarter) and the [Game Studio API](/client) (Sbarter calls your backend).

There are two integration flows. Each has its own flowchart:

| Flow | Your game | Flowchart |
| --- | --- | --- |
| **Redeem flow** | A web game in a WebView inside the Sbarter app. The player has one login, the Sbarter one. Sbarter creates their account at your studio, and a one-time launch code, which your backend redeems, tells you who opened the game. | [Redeem flow: end to end](./redeem-flow.md) |
| **In-app flow** | Your own app or PC game. The player already has an account with you and links it to Sbarter once. | [In-app flow: linking, matches and results](./in-app-flow.md) |

## Who talks to whom

```mermaid
flowchart TB
  subgraph Phone["Player's phone"]
    App["Sbarter app"]
    Page["Your game page<br/>(redeem flow, in the app's WebView)"]
  end
  subgraph Sbarter["Sbarter"]
    IdP["Token URL<br/>keycloak.{env}.sbarter.com / id.sbarter.com"]
    API["Sbarter API<br/>partners.{env}.sbarter.com/{slug}"]
    Core["Sbarter platform<br/>challenges, wallet, results"]
  end
  subgraph Studio["Your studio"]
    BE["Your backend<br/>base URL from the Studio Web Portal"]
  end

  App -- "challenges, Start match" --> Core
  App -- "form POST launchCode + codeVerifier" --> Page
  Page --> BE
  BE -- "client credentials grant" --> IdP
  BE -- "Bearer token: redeem, results,<br/>linking, deep links, lookups" --> API
  API --> Core
  Core -- "X-API-Key: provisioning, session,<br/>challenge events, linking" --> BE
```

- **Your backend → Sbarter** always goes to `https://partners.<env>.sbarter.com/<slug>` with a bearer token from the token URL of the same environment. Each call needs the scope listed in the [endpoint map](#endpoint-map).
- **Sbarter → your backend** goes to the base URL you entered in the Studio Web Portal, with your API key in `X-API-Key`.
- **The app never calls your backend directly.** The only exception is the redeem flow launch: the app opens your launch URL in its WebView.

## Endpoint map

Every endpoint of both flows. **Both** means every studio uses it; each flow page lists only its own.

### Your backend → Sbarter

Host `https://partners.<env>.sbarter.com/<slug>`, bearer token from the client credentials grant.

| Endpoint | Scope | Flow | When |
| --- | --- | --- | --- |
| `POST /realms/studio_investor/protocol/openid-connect/token` (token URL) | — | Both | Get a token; reuse it until it expires |
| [`GET /v1/auth/check`](/server) | any | Both | After setup and after every credential rotation |
| [`POST /v1/game-launches/redeem`](/server/web-game-launch) | any | Redeem | Your launch page received a code |
| [`GET /v1/players/{playerId}`](/server/vgp-players/getplayer) | any | Redeem | Look up one of your players: Sbarter id, username, avatar, country, your games in their library |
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
| [`POST /v1/sbarter/gamer/provision`](/client/web-game-player-provisioning) | Redeem | Before a player's first match in your game |
| [`POST /v1/sbarter/gamer/update`](/client/web-game-player-provisioning) | Redeem | A provisioned player renamed themselves in Sbarter (optional) |
| [`POST /v1/session`](/client/session/paths/~1v1~1session/post) | Both | Both players are ready; register the match |
| [`POST /v1/session/cancel`](/client/session/paths/~1v1~1session~1cancel/post) | Both | Sbarter voided or failed the challenge after the match was registered; close it and send no result |
| `POST /v1/sbarter/gamer/validate/in-app` | In-app | A player starts linking in the Sbarter app |
| `POST /v1/sbarter/gamer/profile` | In-app | Read the linked player's profile snapshot |
| `POST /v1/challenge/creation`, `/invite`, `/acceptance`, `/await-opponent`, `/completion` | Both | Challenge lifecycle events, for your information |

### Sbarter app → your page

| Endpoint | Flow | When |
| --- | --- | --- |
| `POST <your launch URL>` (form: `launchCode`, `codeVerifier`) | Redeem | The player taps Start match |
