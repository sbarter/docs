# In-App Flow: Your Own App with Account Linking

Read this flow if players play in **your own app or PC game**, with an account they already have at your studio. The player links that account to Sbarter once; from then on they create and accept challenges and tournaments in the Sbarter app, play the match in your game, and your backend reports the result.

{% admonition type="info" name="Not your flow?" %}
If your game is a **web game that runs inside the Sbarter app** (the app opens your game page in its WebView), read the [Redeem Flow](../redeem-flow/index.md) instead. There the player never links an account: Sbarter provisions it, and a one-time launch code identifies the player.
{% /admonition %}

## What you implement

| Piece | Direction | Contract |
| --- | --- | --- |
| Link from your game: mint a linking deep link | Your backend → Sbarter | [`POST /v1/linking/deeplink/generate`](/server/vgp-deeplink/generatelinkingdeeplink), scope `linking.deeplink.write` |
| Link from the Sbarter app: confirm inside your game | Sbarter → your backend | [`POST /v1/sbarter/gamer/validate/in-app`](/client/vgp-in-app-confirmation) |
| Return the player's linking decision | Your backend → Sbarter | [`POST /v1/linking/in-app/{requestId}`](/server/vgp-in-app-confirmation), scope `linking.write` |
| Check whether an account is linked | Your backend → Sbarter | [`POST /v1/linking/status`](/server/vgp-link-status), scope `linking.read` |
| Register a match | Sbarter → your backend | [`POST /v1/session`](/client/session/paths/~1v1~1session/post) |
| Report the result | Your backend → Sbarter | [`POST /v1/webhooks/game-studio/match-result`](/server/webhook/postmatchresultwebhook), scope `webhook.write` |

Optional: challenge notifications (`POST /v1/challenge/...`), challenge creation from your game (`POST /v1/challenges/deeplink/generate`) and the games and challenges lookups. See the [endpoint map](../flowcharts/in-app-flow.md#endpoint-map).

## Step by step

Integrating your game with Sbarter follows seven steps, from Studio Web Portal onboarding to production launch. Your studio continues to operate the game and its backend; Sbarter manages competition participation, orchestration and settlement.

![Seven steps to integrate with Sbarter](../getting-started/images/quickstart-seven-steps.svg)

### 1. Onboard (common to both flows)

Complete the commercial and technical onboarding with Sbarter, obtain access to the **Studio Web Portal**, and register your studio and game as instructed. Agree the supported game modes and rulesets. In the portal, open **API Credentials** (key icon) to create your OAuth `client_id` and one-time `client_secret`, with the linking scopes and `webhook.write`.

Sbarter gives you your studio's **slug** and registers each of your games with a `providerGameId`. Get a token and call `GET /v1/auth/check`: `204` confirms that your credentials, studio, slug and the Sbarter gateway are in place.

Your studio starts in **sandbox** mode: Sbarter's simulator plays your side, so you can call the Sbarter API end to end before your own Game Studio API exists. When your API is ready, enter its base URL and the API key for Sbarter-to-studio requests in the Studio Web Portal and switch to **live**.

**Next:** [Environments & Credentials](../getting-started/authentication.md)

### 2. Open the door

Add Sbarter entry points to your game, such as a menu link or competition invitation. For a game-initiated journey, generate a linking deep link and hand it to the player. If the app is not installed, the link opens a Sbarter page showing your game with the app-store links, and the app picks the link up on its first start after installation. Your game can also open challenge creation in Sbarter, prefilled with a format and pledge the player chose in the game.

**Next:** [Notifications & Deep Linking](../guides/notifications.md)

### 3. Link accounts

Support one-time linking between each player's game account and Sbarter account. The journey can start inside your game or the Sbarter app. Use the applicable published linking operations: a deep link minted by your game, or an in-app confirmation requested by Sbarter after the player types their game account id in the Sbarter app. Check linking status when your game needs to confirm completion, including when it regains focus.

**Next:** [Account Linking](../guides/account-linking.md)

### 4. Register sessions

When a 1v1 challenge or tournament match is ready, Sbarter calls the studio-hosted `POST /v1/session` operation with the session and player context, including the `challengeId` also carried by the challenge notifications. Implement idempotent registration using `sessionId`. Direct match-launch information, such as a launch URL, is an integration capability to agree and verify against the current API contract.

**Next:** [1v1 Challenge Integration](../guides/one-v-one.md) · [Tournament Integration](../guides/tournaments.md)

### 5. Bring the player back

Enable players to move from Sbarter into the correct game session with as few steps as possible. Where supported, handle the match launch link so both players reach the preconfigured match; coordinate app-link handling, opponent waiting and fallback behaviour with Sbarter.

**Next:** [Notifications & Deep Linking](../guides/notifications.md)

### 6. Report the result

Send the authoritative server-side match result to the result callback supplied during session registration, with the required authentication and session identifiers. Sbarter validates the result and manages competition settlement or tournament progression. Any studio revenue share or oracle fee is subject to the applicable commercial agreement and supported settlement arrangements.

**Next:** [Game Results & Reconciliation](../guides/game-results.md)

### 7. Test and go live

Exercise the Sbarter API against the sandbox first, then switch to live and complete the agreed conformance scenarios, including linking failures, duplicate session registration, result retries and missing-result handling. Coordinate sign-off and production environment access with Sbarter before launch. Rollout sequencing and supported jurisdictions are agreed separately.

**Next:** [Testing & Releases](../testing/index.md#in-app-flow-scenarios)

> **Implementation status:** This page combines currently published API operations with planned journey capabilities. Follow the linked guides and API Reference for the authoritative contracts, and do not assume proposed launch, eligibility or reconciliation endpoints are already available. Challenge notifications (`/v1/challenge/...`) are published in the Game Studio API.

## Read next

- [Account Linking](../guides/account-linking.md), [1v1 Challenge Integration](../guides/one-v-one.md), [Tournament Integration](../guides/tournaments.md), [Notifications & Deep Linking](../guides/notifications.md).
- [In-app flow flowchart](../flowcharts/in-app-flow.md): linking, matches and results, with the endpoint map.
- [In-App Linking Flow](/level-3-in-app-linking-flow.html) and [Deep Link Flow](/level-3-deeplink-flow.html): sequence diagrams.
- API reference, **In-app flow** groups: [Sbarter API](/server) and [Game Studio API](/client).
