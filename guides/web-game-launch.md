# Web Game Launch

> **Redeem flow.** This guide is part of the [Redeem Flow](../redeem-flow/index.md): web games inside the Sbarter app, no account linking. Players use your own app or PC game? Read the [In-App Flow](../in-app-flow/index.md) instead.

A web game is played inside the Sbarter app: when both players are ready, each taps **Start match** and the app opens your game page in its WebView. The player has one login, the Sbarter one. They never sign up in your game and never link an account; Sbarter creates the game account for them, server to server.

This guide is everything your studio implements for a web game. The step-by-step sequence is on the [Web Game Launch Flow](/level-3-web-game-launch-flow.html) page.

## What you implement

| Piece | Direction | Contract |
| --- | --- | --- |
| Create or reuse a player account | Sbarter → your backend | [`POST /v1/sbarter/gamer/provision`](/client/web-game-player-provisioning) |
| Take a player's new username | Sbarter → your backend | [`POST /v1/sbarter/gamer/update`](/client/web-game-player-provisioning) |
| Register the match, return your match id | Sbarter → your backend | [`POST /v1/session`](/client/session/paths/~1v1~1session/post) (response `matchId`) |
| Game page that receives the launch | Sbarter app WebView → your page | [`POST <your launch URL>`](/client/web-game-launch), form fields `launchCode`, `codeVerifier` |
| Redeem the launch code | Your backend → Sbarter | [`POST /v1/game-launches/redeem`](/server/web-game-launch), any valid token (no scope) |
| Report the result | Your backend → Sbarter | [`POST /v1/webhooks/game-studio/match-result`](/server/webhook/postmatchresultwebhook), scope `webhook.write` |
| Close a match Sbarter cancelled | Sbarter → your backend | [`POST /v1/session/cancel`](/client/session/paths/~1v1~1session~1cancel/post) |
| Look up one of your players (optional) | Your backend → Sbarter | [`GET /v1/players/{playerId}`](/server/vgp-players/getplayer), any valid token (no scope) |

## Before the first match

- **Launch URL and game id.** Give Sbarter the HTTPS page the app opens for your game, per environment, and your `providerGameId` for each game. The launch URL is not your website link.
- **Client credentials** with the scope `webhook.write`, created in the Sbarter web portal. Check the `scope` claim of the issued token.
- **Base URL and API key** for Sbarter → studio calls, entered in the Studio Web Portal, as for every Level 3 game.

## 1. Player accounts

Sbarter calls `POST /v1/sbarter/gamer/provision` with a `playerId` and your `providerGameId` before it registers the player's first match. It is sent once for every one of your games the player adds.

```json
{
  "playerId": "8a4f1c2e-5b6d-4e7f-9a0b-1c2d3e4f5a6b",
  "providerGameId": "some-web-game",
  "sbarterId": "019f0000-0000-7000-8000-0000000000a1",
  "username": "alice",
  "sbarterGameId": "0196f4a0-0000-7000-8000-00000000c0de"
}
```

- `playerId` is an opaque UUID per player **and per studio**. It never changes for that player, it is the same for all your games, it is not the player's Sbarter user id, and another studio gets a different one for the same person.
- Use it as the account key. From then on it is the player's `providerUserId` in every call, both ways.
- `sbarterId` (the player's Sbarter user id) and `username` (their Sbarter username) say who the player is at Sbarter; they always come together. `sbarterGameId` is the game's id in Sbarter's catalogue, next to your `providerGameId`. All three are optional: a backend that ignores them keeps working, and `username` may be empty if Sbarter does not know it yet.
- The call is idempotent on `playerId`: create the account the first time (`201`), answer `200` on a repeat. A repeat may carry another `sbarterGameId` (the player added another of your games) or a newer `username`. Sbarter repeats the call after a timeout or a 5xx.
- You can read what Sbarter knows about a player at any time with `GET /v1/players/{playerId}`: Sbarter id, username, avatar, country and which of your games are in their library. Any valid token of your studio may call it; an unknown id answers `404`.

When a provisioned player renames themselves in Sbarter, Sbarter calls `POST /v1/sbarter/gamer/update`:

```json
{
  "playerId": "8a4f1c2e-5b6d-4e7f-9a0b-1c2d3e4f5a6b",
  "sbarterId": "019f0000-0000-7000-8000-0000000000a1",
  "username": "johnny",
  "updatedAt": "2026-12-04T12:00:00Z"
}
```

- Keep the newest `username` by `updatedAt` and ignore an older one, answering `200` either way: updates may arrive twice or late.
- Answer `404` for a `playerId` you do not know. Sbarter does not retry it.
- The endpoint is optional. Without it Sbarter logs the miss and your game keeps the name it got at provisioning.

## 2. Match registration

When both players are ready, Sbarter calls `POST /v1/session`, as for any Level 3 game, with these differences:

- Each player's `internalId` and `providerUserId` both carry the player's `playerId`.
- Each player also carries `sbarterId` and `username`, so your game can show both players' names without asking Sbarter. They are not part of the "same payload" check: a username may change between two retries of the same `sessionId`.

```json
{
  "challengeId": "0196f4a0-7c1e-7b2a-9d3e-2f1a4b5c6d7e",
  "providerGameId": "some-web-game",
  "sessionId": "4c0e2f9a-1b3d-5e6f-8a9b-0c1d2e3f4a5b",
  "players": [
    {
      "internalId": "8a4f1c2e-5b6d-4e7f-9a0b-1c2d3e4f5a6b",
      "providerUserId": "8a4f1c2e-5b6d-4e7f-9a0b-1c2d3e4f5a6b",
      "sbarterId": "019f0000-0000-7000-8000-0000000000a1",
      "username": "alice"
    },
    {
      "internalId": "3d2c1b0a-9f8e-4d7c-8b6a-5f4e3d2c1b0a",
      "providerUserId": "3d2c1b0a-9f8e-4d7c-8b6a-5f4e3d2c1b0a",
      "sbarterId": "019f0000-0000-7000-8000-0000000000a2",
      "username": "bob"
    }
  ],
  "rules": [],
  "expiresAt": "2026-12-05T12:00:00Z",
  "webhookUrl": "https://partners.sbarter.com/<slug>/v1/webhooks/game-studio/match-result"
}
```
- Players are ordered by seat: seat **1** is the challenge creator, seat **2** the opponent.
- Answer with your own match id: `{"matchId": "..."}`. It is required for web games. Return the same `matchId` when the same `sessionId` is registered again.
- `expiresAt` is the end of the play window.

A match is only offered to the players once registration succeeded. If your backend cannot be reached, Sbarter retries; the players see the match as being prepared.

## 3. Launch

When a player taps **Start match**:

1. The app generates a random `codeVerifier` (PKCE, RFC 7636) and asks Sbarter for a launch code, sending only its S256 challenge. Sbarter checks that the signed-in player takes part in this match and that the match is open, and issues a one-time `launchCode` for that player's seat. It lives **60 seconds**.
2. The app opens your launch URL in its WebView with an HTTPS form POST (`application/x-www-form-urlencoded`): `launchCode` and `codeVerifier`.
3. Your page hands both to your backend, which calls `POST /v1/game-launches/redeem`.
4. Sbarter answers `200` with `providerGameId`, `sessionId`, `matchId`, `playerId`, `seat` and `matchExpiresAt`, and the code is consumed.
   The redeem is also how Sbarter learns that the player opened your game: from the first redeem on, the player counts as **joined**, and their opponent sees it in the app and gets a "has joined" notification. A player whose code you never redeemed has not joined, whatever happened in your game.
5. Start a session for that seat (for example a `Secure`, `HttpOnly` cookie scoped to your host) and redirect to a clean game URL without the code.

The WebView follows page navigations only to the origin of your launch URL and to the origin your launch **first** redirects to. Serve the game page from one of these two: a second redirect to a third host is blocked and the game does not open. Scripts, images, API and WebSocket calls to other hosts are not affected.

Rules for your side:

- **Trust only the redeem answer.** A match id, player id or seat in a page URL identifies nothing. A copied game URL must not let anyone in.
- **Enforce the seat** on every gameplay request and WebSocket connection.
- **Relaunch.** A player may tap **Start match** again while the match is open (the app was closed, the WebView crashed). They arrive with a new code; replace their previous play session for that seat.
- **End access** when the match is over or `matchExpiresAt` has passed.
- **Keep the code and the verifier out of URLs, logs and analytics.**

### When the redeem is refused

Every refusal of the code itself answers `467` with `errorCode` `GI0030`: unknown, expired, already used, issued for a game that is not yours, or a verifier that does not match. Sbarter does not tell these apart, so codes cannot be probed.

| Status | Meaning | What to do |
| --- | --- | --- |
| `467` `GI0030` | The code cannot be redeemed | Show a page with a way back to the app; the player taps **Start match** again |
| `400` | Body does not match the schema | Fix the request |
| `401` / `403` | Token missing or expired / token of another studio, or no `User-Agent` | Fix credentials |
| `503` | Sbarter temporarily unavailable | Retry with the same code while it is still valid |

Do not retry a redeem that may have succeeded: a code works once. If your backend lost the answer, the player gets a new code by tapping **Start match** again.

## 4. Return to the app

When the match is over, navigate the WebView to `sbarter://web-game/close`; a GET to `/web-game/close` on your own host works too. The app closes the WebView and refreshes the challenge, and it always offers its own **Back to challenge** action. Use the return navigation only to close the WebView; it carries no result.

## 5. Result

Send the result to the `webhookUrl` from the registration (`POST /v1/webhooks/game-studio/match-result`) as for any Level 3 game, with these rules:

- `matchId` must be the one you returned at registration; another one is refused with `409`.
- Identify each player by their `playerId` in `providerUserId` and `internalId`.
- **No redeem, no result.** A `win` or a `draw` is accepted only after you redeemed a launch code for **every** player of the match. If one of them never came in through the app, the result is refused with `409` `GI0034` and nothing is settled. `voided` and `failed` need no redeem: send them for a match that could not be played. They void the match - nobody wins and both players get their stake back - and are not a draw.
- Send the result before `expiresAt`. A match with no accepted result by then is **voided** and both players get their stake back; a result that arrives later is not paid out.
- Your result is **final**. Web games have no dispute and no manual result reporting in Sbarter: players cannot submit a result themselves.
- Retries are safe: `sessionId` + `matchId` is the idempotency key. The same result sent again answers `202`.

| Status | Meaning | What to do |
| --- | --- | --- |
| `202` | Accepted, also for a repeat of the same result | Done |
| `409` `GI0034` | `win` or `draw` for a match where not every player's launch code was redeemed | Do not retry. If the match really could not be played, send `voided` |
| `409` `GI0029` | A different result was already accepted for this match | Do not retry; the first result stands |
| `409` | `matchId` is not the one you returned at registration | Fix the request |
| `400` | Body does not match the schema, or the winner is not one of the match players | Fix the request |
| `401` / `403` | Token missing or expired / no `webhook.write` scope | Fix credentials |
| `404` | No session with this `sessionId` for your studio | Check the `sessionId` |
| `500` / `503` | Sbarter temporarily unavailable | Retry with the same body |

## 6. Cancelled matches

If Sbarter voids or fails the challenge after your backend registered the match, it calls `POST /v1/session/cancel`:

```json
{
  "sessionId": "4c0e2f9a-1b3d-5e6f-8a9b-0c1d2e3f4a5b",
  "matchId": "your-match-id",
  "challengeId": "0196f4a0-7c1e-7b2a-9d3e-2f1a4b5c6d7e",
  "providerGameId": "some-web-game",
  "reason": "voided",
  "cancelledAt": "2026-12-05T11:30:00Z"
}
```

- Close the match, let no player into it and send no result for it. A result you already sent stands.
- Answer `200` the first time and on a repeat, `404` for a `sessionId` you never registered. Sbarter treats both as delivered and retries any other answer for about a day.
- Sbarter does not call it for a completed match, nor for a challenge cancelled before the match was registered.

## Security summary

| Threat | Protection |
| --- | --- |
| Someone copies the game URL | The URL carries no permission; only a redeemed code does |
| A launch code leaks on its own | Useless without its verifier, which never leaves the app except in the form POST |
| A code is used twice | Consumed atomically by the first redeem |
| A player takes the other seat | The seat comes from the redeem answer; your game enforces it |
| Another studio redeems your players' codes | A code for another studio's game is refused like an unknown one |
| A result for a match nobody opened | `win` / `draw` need a redeemed code for every player, otherwise `409` `GI0034` |
