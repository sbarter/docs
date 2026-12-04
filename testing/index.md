# Testing & Releases

> **Common to both flows.** This page applies to the [Redeem Flow](../redeem-flow/index.md) (web games in the Sbarter app) and the [In-App Flow](../in-app-flow/index.md) (your own app with account linking).

This is the initial **integration conformance checklist** for a Video Game Studio. It identifies the scenarios to exercise; it does not imply that Sbarter has already published a formal automated certification or production sign-off service.

## Before testing

- [ ] Your studio and game identifiers are registered for the target non-production environment: you have your slug and the `providerGameId` of each game.
- [ ] You have working OAuth client credentials for that environment and can obtain a scoped bearer token.
- [ ] `GET /v1/auth/check` on `https://partners.<env>.sbarter.com/<slug>` answers `204`. A `404` means an unknown slug, a `503` that your studio is not onboarded on this environment yet.
- [ ] For live testing: your Game Studio API base URL and a valid studio-generated `X-API-Key` are entered in the Studio Web Portal for this environment.
- [ ] All endpoints use HTTPS and expose meaningful non-sensitive error responses.
- [ ] Test players are available; for the in-app flow, also the game-side accounts to link.
- [ ] Redeem flow: your HTTPS launch URL is registered for this environment and your client has the `launch.redeem` scope.

## Sandbox and live testing

Each studio is in one mode at a time, and **sandbox is the default**:

1. **Sandbox.** Sbarter's simulator plays your studio: it answers the in-app linking and session calls and posts results back. Use it to exercise your calls to the Sbarter API end to end before your own Game Studio API exists.
2. **Live.** Enter your base URL and API key in the Studio Web Portal and switch to live; Sbarter's calls then reach your Game Studio API. Switching without both is refused (`467`, `errorCode` `VGP0002`).

The mode changes only where Sbarter's calls go. Your calls to the Sbarter API behave the same in both modes.

## Suggested conformance scenarios

Run the scenarios common to both flows, then the ones of your flow.

### Scenarios for both flows

| Scenario | Expected evidence |
| --- | --- |
| Credential check | `GET /v1/auth/check` answers `204` in each environment you use |
| Challenge created from the game | Read games and settings, mint `POST /v1/challenges/deeplink/generate`, see the prefilled creation screen in Sbarter |
| Challenge notifications | Each of `/v1/challenge/creation`, `/invite`, `/acceptance`, `/await-opponent` and `/completion` answers `2xx` within 10 seconds |
| Session registration | Register the players once, using Sbarter's `sessionId` |
| Duplicate registration | Same logical request does not create another session |
| Successful game-server result | Submit to Sbarter's callback and correlate the correct session |
| Duplicate or conflicting result | Demonstrate documented handling without double settlement |
| Failure and recovery | Exercise connectivity loss, token expiry, invalid API key and retry recovery; retry only `503` and network errors |

### Redeem flow scenarios

| Scenario | Expected evidence |
| --- | --- |
| Player provisioning | `POST /v1/sbarter/gamer/provision` creates the account (`201`); the same `playerId` again answers `200` and changes nothing |
| Match registration | `POST /v1/session` answers your `matchId`; the same `sessionId` again returns the same `matchId` |
| Launch and redeem | The app's form POST reaches your launch URL; `POST /v1/game-launches/redeem` answers `200` with `sessionId`, `matchId`, `playerId` and `seat`; your page redirects to a clean URL without the code |
| Refused launch code | A reused or expired code, or a wrong `codeVerifier`, answers `467` `GI0030`; your page offers a way back to the app |
| Relaunch | A second **Start match** brings a new code; your game replaces the player's previous play session for that seat |
| No redeem, no result | A `win` or `draw` before every player's code was redeemed answers `409` `GI0034`; `voided` for the same match answers `202` |
| Wrong match id | A result with a `matchId` other than the registered one answers `409` |
| Expiry | With no result by `expiresAt`, the match is voided and both stakes are refunded |

### In-app flow scenarios

| Scenario | Expected evidence |
| --- | --- |
| Game-first account linking | Generate the deep link, open it in the Sbarter app, see **Game connected** and confirm `linked: true` on the status call |
| Deep link with a destination | A `tournament` destination works for an unlinked player; a `challenge` destination for an unlinked player is `403` |
| Sbarter-initiated linking | Answer `202` at once, process the in-game request and return the decision with `confirmedAt` to the supplied `webhookUrl` |
| Repeated or late in-app decision | A second decision on the same `requestId` gets `409`; a decision after `expiresAt` is stored as expired; a repeated validation request is treated as the same attempt |
| Binding conflicts and expired links | Reject safely without binding the wrong identities (`GI0023`; expired or used links refused to the player) |
| Accepted decision with profile snapshot | `accepted` carries `providerDisplayName`, `profileCapturedAt` and `profileStats` |
| Missing or late result | Verify the outcome against an explicitly agreed missing-result policy |
| Game return link | Validate launch, expiry and fallback behaviour **when that capability is available** |

## Evidence to retain

Keep test scenario IDs, anonymised correlation identifiers, the environment, timestamps and a pass/fail record. Never include raw secrets in conformance evidence.

## Go-live decision

Sbarter and the studio should review the conformance record, resolve contract ambiguities, agree support responsibilities and confirm production configuration before rollout. **Production approval, credential availability and supported territories require explicit confirmation**, rather than being assumed from a successful staging test.

Refer to [Security & Operations](../operations/index.md), [Choose Your Flow](../getting-started/quickstart.md) and [Integration Status & Open Decisions](../operations/integration-status.md).
