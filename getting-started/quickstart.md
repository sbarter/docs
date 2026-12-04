# Quick Start: Choose Your Flow

Sbarter integrates games in one of **two flows**. Pick yours first: each flow has its own step-by-step page, guides, flowchart and API groups, and you can skip the other one entirely.

| | Redeem flow | In-app flow |
| --- | --- | --- |
| **Where the game runs** | Inside the Sbarter app, in a WebView | Your own app or PC game |
| **Player account at your studio** | Created by Sbarter, server to server (`POST /v1/sbarter/gamer/provision`) | The player's existing account |
| **How Sbarter knows who plays** | A one-time launch code with PKCE, which your backend redeems | The player links their account once (from the Sbarter app or from your game) |
| **Match registration** | `POST /v1/session`, you answer with your `matchId` | `POST /v1/session` |
| **Result** | Final. `win` / `draw` only after every player's launch code was redeemed; no result by expiry → void and refund | Server-authoritative result; missing-result rules per competition |
| **Start here** | [Redeem Flow →](../redeem-flow/index.md) | [In-App Flow →](../in-app-flow/index.md) |

## Common to both flows

Whichever flow you pick, the first steps are the same.

1. **Onboard.** Get access to the **Studio Web Portal**. Sbarter gives you your studio's **slug** and registers each of your games with a `providerGameId`.
2. **Create client credentials.** In the portal, open **API Credentials** (key icon) and create your OAuth `client_id` and one-time `client_secret`. The scopes depend on your flow: `launch.redeem` + `webhook.write` for the redeem flow, the linking scopes + `webhook.write` for the in-app flow. See [OAuth scopes](./authentication.md#oauth-scopes).
3. **Get a token and check it.** Request a token with the client credentials grant and call `GET /v1/auth/check` on `https://partners.<env>.sbarter.com/<slug>`. `204` confirms that your credentials, studio, slug and the Sbarter gateway are in place. See [Environments & Credentials](./authentication.md).
4. **Start in sandbox.** Every studio starts in **sandbox** mode: Sbarter's simulator plays your side, so you can call the Sbarter API end to end before your own Game Studio API exists. When your API is ready, enter its base URL and the API key for Sbarter → studio calls in the Studio Web Portal and switch to **live**.
5. **Follow your flow.** Continue with the [Redeem Flow](../redeem-flow/index.md) or the [In-App Flow](../in-app-flow/index.md).
6. **Report results.** Both flows send the result to the `webhookUrl` from the match registration. See [Game Results & Reconciliation](../guides/game-results.md).
7. **Test and go live.** Run the [conformance scenarios](../testing/index.md) for your flow, then agree production access with Sbarter.

## Shared reference

- [Environments & Credentials](./authentication.md): hosts, token URL, scopes, `X-API-Key`, sandbox and live.
- [Game Results & Reconciliation](../guides/game-results.md): the result webhook and its idempotency.
- [Security & Operations](../operations/index.md): errors, `467` business refusals, retries and timeouts.
- [Flowcharts](../flowcharts/index.md): who talks to whom, and every endpoint by flow.
