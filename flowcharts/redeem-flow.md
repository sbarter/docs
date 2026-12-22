---
pageClass: sb-wide
aside: false
---

# Redeem Flow: End to End

Web games in the Sbarter app's WebView: provisioning, match registration, launch code with PKCE, redeem and result. Shared pieces (credentials, results basics, errors) are on the [overview](./index.md). Not your flow? See the [in-app flow](./in-app-flow.md).

```mermaid
flowchart TD
  O1(["Onboarding"]) --> O2["Studio Web Portal: base URL + API key,<br/>client credentials with webhook.write"]
  O2 --> O3["Give Sbarter your HTTPS launch URL<br/>and your providerGameId per game"]
  O3 --> O4["GET /v1/auth/check → 200"]

  O4 --> A0(["Player adds your game in Sbarter"])
  A0 --> R1["Sbarter → you<br/>POST /v1/sbarter/gamer/provision<br/>playerId, providerGameId, sbarterId, username<br/>idempotent on playerId"]
  R1 --> R0(["Challenge accepted, both players tap Ready"])
  R0 --> R2["Sbarter → you<br/>POST /v1/session<br/>players by seat, expiresAt, webhookUrl"]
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
  P0 -. "Sbarter voided the challenge" .-> P8["Sbarter → you<br/>POST /v1/session/cancel<br/>close the match, send no result"]
  P0 -. "no result by expiresAt" .-> P6["Match voided,<br/>both stakes refunded"]
  P1 --> P3{"Code redeemed for every player<br/>and matchId is the registered one?"}
  P3 -- "no" --> P4["409 GI0034 or 409<br/>nothing settled, do not retry"]
  P3 -- "yes" --> P5["202: result settled,<br/>challenge completed"]
  P2 --> P7["202: match voided,<br/>both stakes refunded"]

  P5 --> E1["Game navigates to sbarter://web-game/close<br/>app closes the WebView, challenge card refreshes"]
  P7 --> E1
  P6 --> E1
  P8 --> E1
```

| Step | Call | Direction | Notes |
| --- | --- | --- | --- |
| 1 | [`POST /v1/sbarter/gamer/provision`](/client/web-game-player-provisioning) | Sbarter → you | `201` first time, `200` on a repeat. `playerId` is the account key from then on; `sbarterId`, `username` and `sbarterGameId` say who the player is at Sbarter (optional) |
| 2 | [`POST /v1/session`](/client/session/paths/~1v1~1session/post) | Sbarter → you | Answer `{"matchId": "..."}`; the same `matchId` for the same `sessionId` |
| 3 | `POST <your launch URL>` | App → your page | Form fields `launchCode`, `codeVerifier`. Keep both out of URLs and logs |
| 4 | [`POST /v1/game-launches/redeem`](/server/web-game-launch) | You → Sbarter | Any valid token of your studio, no scope. Trust only this answer for match, player and seat |
| 5 | [`POST /v1/webhooks/game-studio/match-result`](/server/webhook/postmatchresultwebhook) | You → Sbarter | Scope `webhook.write`. `win` / `draw` need a redeemed code for every player; `voided` / `failed` void the match and refund both stakes. Final, no disputes |
| 6 | `sbarter://web-game/close` | Your page → app | Closes the WebView. Carries no result |
| — | [`POST /v1/session/cancel`](/client/session/paths/~1v1~1session~1cancel/post) | Sbarter → you | Only when Sbarter voids or fails the challenge after registration. Answer `200` (also on a repeat) or `404` for an unknown `sessionId` |

Details and every error code: [Redeem flow](/redeem-flow/index.md), [Web Game Launch](/guides/web-game-launch.md) and the [Web Game Launch Flow](/level-3-web-game-launch-flow.html) sequence diagram.

## Endpoint map

### Your backend → Sbarter

Host `https://partners.<env>.sbarter.com/<slug>`, bearer token from the client credentials grant.

| Endpoint | Scope | Flow | When |
| --- | --- | --- | --- |
| `POST /realms/studio_investor/protocol/openid-connect/token` (token URL) | — | Both | Get a token; reuse it until it expires |
| [`GET /v1/auth/check`](/server) | any | Both | After setup and after every credential rotation |
| [`POST /v1/game-launches/redeem`](/server/web-game-launch) | any | Redeem | Your launch page received a code |
| [`GET /v1/players/{playerId}`](/server/vgp-players/getplayer) | any | Redeem | Look up one of your players: Sbarter id, username, avatar, country, your games in their library |
| [`POST /v1/webhooks/game-studio/match-result`](/server/webhook/postmatchresultwebhook) | `webhook.write` | Both | A match ended (send it to the `webhookUrl` of the session) |
| `POST /v1/challenges/deeplink/generate` | `linking.deeplink.write` | Both | Open challenge creation in the app, prefilled |
| `GET /v1/games`, `GET /v1/games/{gameUUID}/settings` | any | Both | Your games and their challenge settings |
| `GET /v1/challenges/types`, `GET /v1/challenges` | any | Both | Challenge types and active challenges in your games |

### Sbarter → your backend

Your base URL from the Studio Web Portal, header `X-API-Key`.

| Endpoint | Flow | When |
| --- | --- | --- |
| [`POST /v1/sbarter/gamer/provision`](/client/web-game-player-provisioning) | Redeem | A player adds one of your games; before their first match |
| [`POST /v1/sbarter/gamer/update`](/client/web-game-player-provisioning) | Redeem | A provisioned player renamed themselves in Sbarter (optional) |
| [`POST /v1/session`](/client/session/paths/~1v1~1session/post) | Both | Both players are ready; register the match |
| [`POST /v1/session/cancel`](/client/session/paths/~1v1~1session~1cancel/post) | Both | Sbarter voided or failed the challenge after the match was registered; close it and send no result |
| `POST /v1/challenge/creation`, `/invite`, `/acceptance`, `/await-opponent`, `/completion` | Both | Challenge lifecycle events, for your information |

### Sbarter app → your page

| Call | Flow | When |
| --- | --- | --- |
| `POST <your launch URL>` (form: `launchCode`, `codeVerifier`) | Redeem | The player taps Start match |
| Your page → `sbarter://web-game/close` | Redeem | Close the WebView and go back to the challenge |
