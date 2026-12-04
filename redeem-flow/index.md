# Redeem Flow: Web Games in the Sbarter App

Read this flow if your game is a **web game that runs inside the Sbarter app**: when both players are ready, each taps **Start match** and the app opens your game page in its WebView.

The player has one login, the Sbarter one. They never sign up in your game and never link an account: Sbarter creates their game account at your studio, server to server, and a one-time **launch code** tells your backend which player opened the game. Your backend **redeems** that code, which is where the flow gets its name.

{% admonition type="info" name="Not your flow?" %}
If players play in **your own app or PC game** with an account they already have at your studio, read the [In-App Flow](../in-app-flow/index.md) instead. Account linking, linking deep links and in-game confirmation are not part of the redeem flow.
{% /admonition %}

## What you implement

| Step | Piece | Direction | Contract |
| --- | --- | --- | --- |
| 1 | Create or reuse a player account | Sbarter → your backend | [`POST /v1/sbarter/gamer/provision`](/client/web-game-player-provisioning) |
| 2 | Register the match, return your `matchId` | Sbarter → your backend | [`POST /v1/session`](/client/session/paths/~1v1~1session/post) |
| 3 | Game page that receives the launch | Sbarter app WebView → your page | [`POST <your launch URL>`](/client/web-game-launch), form fields `launchCode`, `codeVerifier` |
| 4 | Redeem the launch code | Your backend → Sbarter | [`POST /v1/game-launches/redeem`](/server/web-game-launch), any valid token of your studio |
| 5 | Report the result | Your backend → Sbarter | [`POST /v1/webhooks/game-studio/match-result`](/server/webhook/postmatchresultwebhook), scope `webhook.write` |

Optional, shared with the in-app flow: challenge notifications (`POST /v1/challenge/...`) and the games and challenges lookups. See the [endpoint map](../flowcharts/redeem-flow.md#endpoint-map).

## Step by step

### 0. Onboard (common to both flows)

Get Studio Web Portal access, your slug and the `providerGameId` of each game, create client credentials and check them with `GET /v1/auth/check`. See [Environments & Credentials](../getting-started/authentication.md).

For the redeem flow, also:

- Ask for the **`webhook.write`** scope and check the `scope` claim of the issued token. The redeem call needs no scope: any valid token of your studio is accepted.
- Give Sbarter the **HTTPS launch URL** the app opens for your game, per environment. Only HTTPS origins you registered are allowed in the WebView.
- Enter your backend base URL and the API key for Sbarter → studio calls in the Studio Web Portal.

### 1. Provision players

Before a player's first match in your game, Sbarter calls `POST /v1/sbarter/gamer/provision` with an opaque `playerId` (one per player **and** per studio) and your `providerGameId`. Use `playerId` as the account key; it is the player's `providerUserId` in every later call. The call is idempotent: `201` the first time, `200` on a repeat.

[Details: Player accounts →](../guides/web-game-launch.md)

### 2. Register the match

When both players are ready, Sbarter calls `POST /v1/session` with the players ordered by seat (seat 1 = challenge creator). Answer with your own `{"matchId": "..."}` and return the same one when the same `sessionId` comes again. The match is offered to the players only after registration succeeded.

[Details: Match registration →](../guides/web-game-launch.md)

### 3. Launch code and PKCE

The player taps **Start match**. The app creates a PKCE `codeVerifier`, gets a one-time `launchCode` for the player's seat (valid **60 seconds**) and opens your launch URL with an HTTPS form POST carrying `launchCode` and `codeVerifier`.

### 4. Redeem

Your backend calls `POST /v1/game-launches/redeem` with both values. The `200` answer (`sessionId`, `matchId`, `playerId`, `seat`, `matchExpiresAt`) is the only thing you trust: start a session for that seat and redirect to a clean game URL. From the first redeem the player counts as **joined**. Every refusal of the code is `467` `GI0030`; the player taps **Start match** again.

[Details: Launch and refusals →](../guides/web-game-launch.md)

### 5. Report the result

Send the result to the `webhookUrl` from the registration, quoting your registered `matchId` and each player's `playerId`.

- **No redeem, no result.** A `win` or `draw` is accepted only after a launch code was redeemed for **every** player of the match; otherwise `409` `GI0034` and nothing is settled. `voided` and `failed` need no redeem.
- **Expiry → void and refund.** A match with no accepted result by `expiresAt` is voided and both players get their stake back.
- **Final.** Web games have no disputes and no manual result reporting.

[Details: Result →](../guides/web-game-launch.md) · [Results basics, common to both flows →](../guides/game-results.md)

### 6. Test and go live

Switch your studio to live with your base URL and API key, run the [redeem flow scenarios](../testing/index.md#redeem-flow-scenarios) on development or staging, then agree production access with Sbarter.

## Read next

- [Web Game Launch](../guides/web-game-launch.md): the full guide with every rule and error code.
- [Redeem flow flowchart](../flowcharts/redeem-flow.md): the end-to-end picture and endpoint map.
- [Web Game Launch Flow](/level-3-web-game-launch-flow.html): the sequence diagram.
- API reference, **Redeem flow** groups: [Sbarter API](/server) and [Game Studio API](/client).
