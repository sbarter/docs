---
pageClass: sb-wide
aside: false
---

# Flowcharts

How every Level 3 endpoint fits together: who calls whom, in which order, and what happens when a call is refused. The contracts themselves are in the [Sbarter API](/server) (your backend calls Sbarter) and the [Game Studio API](/client) (Sbarter calls your backend).

There are two kinds of Level 3 games:

- **Web game**: your game runs in a WebView inside the Sbarter app. The player has one login, the Sbarter one. Sbarter creates their account at your studio, and a one-time launch code tells you who opened the game.
- **App game**: your own app or PC game. The player already has an account with you and links it to Sbarter once.

## Who talks to whom

```mermaid
flowchart TB
  subgraph Phone["Player's phone"]
    App["Sbarter app"]
    Page["Your game page<br/>(web games, in the app's WebView)"]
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
- **The app never calls your backend directly.** The only exception is the web game launch: the app opens your launch URL in its WebView.

## Web game: end to end

```mermaid
flowchart TD
  O1(["Onboarding"]) --> O2["Studio Web Portal: base URL + API key,<br/>client credentials with webhook.write"]
  O2 --> O3["Give Sbarter your HTTPS launch URL"]
  O3 --> O4["GET /v1/auth/check → 200"]

  O4 --> R0(["Challenge accepted, both players tap Ready"])
  R0 --> R1["Sbarter → you<br/>POST /v1/sbarter/gamer/provision<br/>once per player and game, idempotent on playerId"]
  R1 --> R2["Sbarter → you<br/>POST /v1/session<br/>players by seat, expiresAt, webhookUrl"]
  R2 --> R3{"201 with your matchId?"}
  R3 -- "error or timeout" --> R4["Sbarter retries,<br/>players see the match as being prepared"]
  R4 --> R2
  R3 -- "yes" --> L0["App shows Start match"]

  L0 --> L1["Player taps Start match<br/>app gets a one-time launchCode for their seat, 60 s"]
  L1 --> L2["App → your launch URL<br/>form POST launchCode + codeVerifier"]
  L2 --> L3["Your backend → Sbarter<br/>POST /v1/game-launches/redeem"]
  L3 --> L4{"Answer"}
  L4 -- "467 GI0030" --> L5["Show a way back to the app,<br/>player taps Start match again"]
  L5 --> L1
  L4 -- "200: sessionId, matchId,<br/>playerId, seat, matchExpiresAt" --> L6["Player is joined,<br/>opponent sees it in the app"]
  L6 --> L7["Seat session cookie,<br/>redirect to a clean game URL, play"]

  L7 --> P0{"How did the match end?"}
  P0 -- "played to the end" --> P1["Your backend → Sbarter<br/>POST webhookUrl: win or draw"]
  P0 -- "could not be played" --> P2["POST webhookUrl: voided or failed"]
  P0 -. "no result by expiresAt" .-> P6["Match voided,<br/>both stakes refunded"]
  P1 --> P3{"Code redeemed for every player<br/>and matchId is the registered one?"}
  P3 -- "no" --> P4["409 GI0034 or 409<br/>nothing settled, do not retry"]
  P3 -- "yes" --> P5["202: result settled,<br/>challenge completed"]
  P2 --> P7["202: match voided,<br/>both stakes refunded"]

  P5 --> E1["Player returns to the app,<br/>challenge card refreshes"]
  P7 --> E1
  P6 --> E1
```

| Step | Call | Direction | Notes |
| --- | --- | --- | --- |
| 1 | [`POST /v1/sbarter/gamer/provision`](/client/web-game-player-provisioning) | Sbarter → you | `201` first time, `200` on a repeat. `playerId` is the account key from then on; `sbarterId`, `username` and `sbarterGameId` say who the player is at Sbarter (optional) |
| 2 | [`POST /v1/session`](/client/session/paths/~1v1~1session/post) | Sbarter → you | Answer `{"matchId": "..."}`; the same `matchId` for the same `sessionId` |
| 3 | `POST <your launch URL>` | App → your page | Form fields `launchCode`, `codeVerifier`. Keep both out of URLs and logs |
| 4 | [`POST /v1/game-launches/redeem`](/server/web-game-launch) | You → Sbarter | Any valid token, no scope. Trust only this answer for match, player and seat |
| 5 | [`POST /v1/webhooks/game-studio/match-result`](/server/webhook/postmatchresultwebhook) | You → Sbarter | Scope `webhook.write`. `win` / `draw` need a redeemed code for every player. Final, no disputes |

Details and every error code: [Web Game Launch](/guides/web-game-launch.md) and the [Web Game Launch Flow](/level-3-web-game-launch-flow.html) sequence diagram.

## App game: linking, matches and results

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

Details: [Account Linking](/guides/account-linking.md), [1v1 Challenge Integration](/guides/one-v-one.md), [Game Results & Reconciliation](/guides/game-results.md), and the [In-App Linking Flow](/level-3-in-app-linking-flow.html) and [Deep Link Flow](/level-3-deeplink-flow.html) pages.

## Endpoint map

### Your backend → Sbarter

Host `https://partners.<env>.sbarter.com/<slug>`, bearer token from the client credentials grant.

| Endpoint | Scope | Used by | When |
| --- | --- | --- | --- |
| `POST /realms/studio_investor/protocol/openid-connect/token` (token URL) | — | All | Get a token; reuse it until it expires |
| [`GET /v1/auth/check`](/server) | any | All | After setup and after every credential rotation |
| [`POST /v1/game-launches/redeem`](/server/web-game-launch) | any | Web games | Your launch page received a code |
| [`POST /v1/webhooks/game-studio/match-result`](/server/webhook/postmatchresultwebhook) | `webhook.write` | All | A match ended (send it to the `webhookUrl` of the session) |
| `POST /v1/linking/in-app/{requestId}` | `linking.write` | App games | The player answered an in-app linking request |
| `POST /v1/linking/deeplink/generate` | `linking.deeplink.write` | App games | Link a player from inside your game |
| `POST /v1/challenges/deeplink/generate` | `linking.deeplink.write` | All | Open challenge creation in the app, prefilled |
| `POST /v1/linking/status` | `linking.read` | App games | Check whether one of your accounts is linked |
| `GET /v1/games`, `GET /v1/games/{gameUUID}/settings` | any | All | Your games and their challenge settings |
| `GET /v1/challenges/types`, `GET /v1/challenges` | any | All | Challenge types and active challenges in your games |

### Sbarter → your backend

Your base URL from the Studio Web Portal, header `X-API-Key`.

| Endpoint | Used by | When |
| --- | --- | --- |
| [`POST /v1/sbarter/gamer/provision`](/client/web-game-player-provisioning) | Web games | Before a player's first match in your game |
| [`POST /v1/sbarter/gamer/update`](/client/web-game-player-provisioning) | Web games | A provisioned player renamed themselves in Sbarter (optional) |
| [`POST /v1/session`](/client/session/paths/~1v1~1session/post) | All | Both players are ready; register the match |
| [`POST /v1/session/cancel`](/client/session/paths/~1v1~1session~1cancel/post) | All | Sbarter voided or failed the challenge after the match was registered; close it and send no result |
| `POST /v1/sbarter/gamer/validate/in-app` | App games | A player starts linking in the Sbarter app |
| `POST /v1/sbarter/gamer/profile` | App games | Read the linked player's profile snapshot |
| `POST /v1/challenge/creation`, `/invite`, `/acceptance`, `/await-opponent`, `/completion` | All | Challenge lifecycle events, for your information |

### Sbarter app → your page

| Endpoint | Used by | When |
| --- | --- | --- |
| `POST <your launch URL>` (form: `launchCode`, `codeVerifier`) | Web games | The player taps Start match |
