# Getting Started

Integrating a video game with Sbarter involves **two API directions**: your backend calls the [Sbarter API](/server), while Sbarter calls the [Game Studio API](/client) hosted by your team.

## Choose your flow first

- **[Redeem Flow](../redeem-flow/index.md):** a web game in a WebView inside the Sbarter app; Sbarter provisions the player, your backend redeems a launch code.
- **[In-App Flow](../in-app-flow/index.md):** your own app or PC game; the player links their existing account. The stages below follow this flow.

Not sure? [Compare the flows](./quickstart.md).

## Recommended reading order

1. [Introduction](./introduction.md): Understand the player experience and the integration scope.
2. [Integration Model](./architecture.md): Identify which party owns each part of the lifecycle.
3. [Environments & Credentials](./authentication.md): Obtain Studio Web Portal access, generate OAuth credentials and secure the API-to-API connection.
4. [Choose Your Flow](./quickstart.md), then your flow's overview: Follow the implementation and validation steps.

## Integration at a glance (in-app flow)

| Stage | Your next action | Further information |
| --- | --- | --- |
| 1. Onboard | Arrange Studio Web Portal access, your slug and `providerGameId`, then confirm connectivity with `GET /v1/auth/check` | [Environments & Credentials](./authentication.md) |
| 2. Provide entry points | Add game-to-Sbarter entry points and linking deep links | [Notifications & Deep Linking](../guides/notifications.md) |
| 3. Link accounts | Bind the correct player identities | [Account Linking](../guides/account-linking.md) |
| 4. Register sessions | Implement the Sbarter-initiated session call | [1v1 Integration](../guides/one-v-one.md) |
| 5. Return to the game | Plan the game launch/return handler; final contract remains to be agreed | [Notifications & Deep Linking](../guides/notifications.md) |
| 6. Report a result | Submit the server-authoritative session result | [Game Results & Reconciliation](../guides/game-results.md) |
| 7. Test and release | Validate against the sandbox, then your live API, before any production rollout | [Testing & Releases](../testing/index.md) |

> **Implementation status:** The published OpenAPI reference defines account-linking, game and challenge lookup, challenge-notification, session-registration and result operations. Not every step above has an available API contract yet. See [Integration Status & Open Decisions](../operations/integration-status.md).
