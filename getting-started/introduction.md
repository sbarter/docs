# Introduction

> **Common to both flows.** This page applies to the [Redeem Flow](../redeem-flow/index.md) (web games in the Sbarter app) and the [In-App Flow](../in-app-flow/index.md) (your own app with account linking).

Sbarter enables eligible players to participate in skill-based challenges and tournaments using games they already play. The game studio integrates its existing game with Sbarter rather than implementing the competition, registration or financial-settlement experience itself.

## Two integration flows

| Flow | Your game | Start here |
| --- | --- | --- |
| **Redeem flow** | A web game in a WebView inside the Sbarter app. Sbarter provisions the player's account at your studio; your backend redeems a one-time launch code to learn who plays. | [Redeem Flow](../redeem-flow/index.md) |
| **In-app flow** | Your own app or PC game. The player links the account they already have at your studio. | [In-App Flow](../in-app-flow/index.md) |

Credentials, session registration, results, challenge notifications and errors are common to both.

## What your integration does (in-app flow)

For the redeem flow, see [what you implement](../redeem-flow/index.md#what-you-implement).

1. **Account linking:** establish an association between a player's Sbarter identity and their stable game-studio account identifier.
2. **Session registration:** accept a game-session registration request from Sbarter for two linked players.
3. **Contest results:** deliver the authoritative game result to Sbarter using the callback URL provided during session registration.
4. **Challenge notifications:** receive Sbarter's notices when a challenge in your game is created, an invitation is sent, a challenge is accepted, a player is waiting for the opponent and a challenge is completed, and decide how to surface them in the game.

Your game can also open challenge creation in the Sbarter app, prefilled with a format and pledge the player chose in the game. When a player confirms linking inside your game, your decision carries the player's profile snapshot, which may contain game-specific statistics in `profileStats`.

## Responsibilities

| Sbarter | Game studio |
| --- | --- |
| Player experience for challenges and tournaments | Game-account identification and authentication |
| Competition participation and eligibility decisions | Game session registration and execution |
| Competition results interpretation and financial settlement | Authoritative gameplay data and contest outcomes |
| Sbarter account linking and token issuance | In-game linking confirmation when used |

## Two API directions

**Sbarter API:** hosted by Sbarter; called by the game studio. Refer to `server.yaml` under **API Reference**.

**Game Studio API:** implemented and hosted by the game studio; called by Sbarter. Refer to `client.yaml` under **API Reference**.

Each studio has one Sbarter API host, `https://partners.<env>.sbarter.com/<slug>`, served by a studio adapter on Sbarter's side. Until your Game Studio API is live, Sbarter's sandbox plays your side. See [Integration Model](./architecture.md).

## Continue

- [Integration Architecture](./architecture.md)
- [Quick Start](./quickstart.md)
- [Authentication & Credentials](./authentication.md)
