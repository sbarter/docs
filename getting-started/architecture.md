# Integration Model

> **Common to both flows.** This page applies to the [Redeem Flow](../redeem-flow/index.md) (web games in the Sbarter app) and the [In-App Flow](../in-app-flow/index.md) (your own app with account linking).

Sbarter orchestrates the competition while the game studio operates the game and supplies its authoritative results. The published integration is built around HTTPS APIs and a Sbarter-hosted result callback.

![Sbarter Integration Architecture](../guides/images/Sbarter_Integration_Architecture.png)

## One host per studio

- **Your Sbarter API host.** Your backend calls `https://partners.<env>.sbarter.com/<slug>`; the slug is given by Sbarter at onboarding. See [Environments](./authentication.md#environments).
- **An adapter on Sbarter's side.** Behind that host, a studio adapter checks your token (it carries your studio id), calls your Game Studio API with the key you issued, and builds the callback URLs (`webhookUrl`) Sbarter sends you.
- **Your own API.** If your studio already has an API for these interactions, Sbarter can map to it in your adapter instead of you implementing the Game Studio API as published.
- **Sandbox first.** Until your API is live, Sbarter's simulator answers in its place, so the Sbarter API can be exercised end to end. See [Sandbox and live mode](./authentication.md#sandbox-and-live-mode).

## Interaction directions

| Interaction | Flow | Caller → receiver | Published operation |
| --- | --- | --- | --- |
| Check credentials end to end | Both | Game studio → Sbarter | `GET /v1/auth/check` |
| Create or reuse a player account | Redeem | Sbarter → Game studio | `POST /v1/sbarter/gamer/provision` |
| Open the game page with a launch code | Redeem | Sbarter app → Game studio page | `POST <your launch URL>` |
| Redeem a launch code | Redeem | Game studio → Sbarter | `POST /v1/game-launches/redeem` |
| Take a player's new username | Redeem | Sbarter → Game studio | `POST /v1/sbarter/gamer/update` |
| Look up one of your players | Redeem | Game studio → Sbarter | `GET /v1/players/{playerId}` |
| Generate an account-linking deep link | In-app | Game studio → Sbarter | `POST /v1/linking/deeplink/generate` |
| Check game-account linking status | In-app | Game studio → Sbarter | `POST /v1/linking/status` |
| Request in-game linking confirmation | In-app | Sbarter → Game studio | `POST /v1/sbarter/gamer/validate/in-app` |
| Return a linking decision | In-app | Game studio → Sbarter | `POST /v1/linking/in-app/{requestId}` |
| Retrieve a player profile snapshot | In-app | Sbarter → Game studio | `POST /v1/sbarter/gamer/profile` (published, not called in the current Level 3 flow) |
| List your games and their challenge settings | Both | Game studio → Sbarter | `GET /v1/games`, `GET /v1/games/{gameUUID}/settings` |
| List active challenges and challenge types | Both | Game studio → Sbarter | `GET /v1/challenges`, `GET /v1/challenges/types` |
| Open challenge creation in Sbarter from the game | Both | Game studio → Sbarter | `POST /v1/challenges/deeplink/generate` |
| Challenge notifications | Both | Sbarter → Game studio | `POST /v1/challenge/creation`, `/invite`, `/acceptance`, `/await-opponent`, `/completion` |
| Register a game session | Both | Sbarter → Game studio | `POST /v1/session` |
| Cancel a registered game session (challenge voided or failed) | Both | Sbarter → Game studio | `POST /v1/session/cancel` |
| Submit contest results | Both | Game studio → Sbarter | `POST /v1/webhooks/game-studio/match-result` |

See **API Reference** in the left navigation for the authoritative request and response schemas.

## Player identity per flow

**Redeem flow:** there is no linking. Sbarter creates the player's account at your studio with `POST /v1/sbarter/gamer/provision`, and a one-time launch code, which your backend redeems, tells you which player opened your game page. See the [Redeem Flow](../redeem-flow/index.md).

**In-app flow:** the player links their existing account once, with one of the linking patterns below. See the [In-App Flow](../in-app-flow/index.md).

## Linking patterns (in-app flow)

**Game-studio initiated:** the studio generates a single-use deep link (valid at most 15 minutes) for its authenticated player. The player opens it, signs in to Sbarter and the account is linked at once. The studio can subsequently query linking status. Redeeming the deep link does not itself trigger a studio callback.

**Sbarter initiated:** the player adds the game in the Sbarter app and types their game account id. Sbarter requests in-game confirmation for that `providerUserId`; the studio answers `202` at once, presents the confirmation to the player and calls the exact `webhookUrl` supplied by Sbarter to return the decision.

A game account can be linked to one Sbarter player at a time (`errorCode` `GI0023`). See [Account Linking](../guides/account-linking.md).

## Session and result flow

1. Sbarter identifies two linked participants.
2. Sbarter calls the studio's `POST /v1/session` with the canonical Sbarter `sessionId`, the `challengeId` the challenge notifications carried, both player identifiers, expiry information and `webhookUrl`.
3. The studio registers the session. In the redeem flow it answers with its own `matchId`. Retrying the same effective request using the same `sessionId` must not create a duplicate.
4. When the game ends, the studio submits its result to the supplied Sbarter callback. Duplicate logical results are safe when correlated by `sessionId + matchId`.
5. Sbarter processes the result under the applicable competition rules.

## Authentication by direction

- **Studio → Sbarter:** OAuth 2.0 client credentials with appropriate grants.
- **Sbarter → Studio:** the studio's `X-API-Key` as specified in the published Game Studio API. Every call is a `POST` with a JSON body; Sbarter waits up to 10 seconds, any `2xx` counts as delivered, `4xx` as a refusal, and `5xx`, `429` or a timeout as the studio being unavailable. See [How Sbarter calls your API](./authentication.md#how-sbarter-calls-your-api).

Call `GET /v1/auth/check` after onboarding: `204` means the token, studio, slug and gateway are all in place.

