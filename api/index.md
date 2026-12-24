# API Reference

The Sbarter integration consists of two API interfaces, each with a different implementation responsibility. In both references the endpoints are **grouped by flow**: *Both flows*, *Redeem flow* (web games in the Sbarter app) and *In-app flow* (your own app with account linking). Implement the groups of your flow and skip the others.

## Sbarter API

Endpoints hosted by Sbarter and called by game studios. [View Sbarter API](/server)

| Group | Endpoints |
| --- | --- |
| Both flows | Token URL, `GET /v1/auth/check`, `POST /v1/webhooks/game-studio/match-result`, games and challenges lookups, `POST /v1/challenges/deeplink/generate` |
| Redeem flow | `POST /v1/game-launches/redeem` |
| In-app flow | `POST /v1/linking/in-app/{requestId}`, `POST /v1/linking/deeplink/generate`, `POST /v1/linking/status` |

## Game Studio API

Endpoints that game studios implement and expose to Sbarter. [View Game Studio API](/client)

| Group | Endpoints |
| --- | --- |
| Both flows | `POST /v1/session`, challenge notifications `POST /v1/challenge/...` |
| Redeem flow | `POST /v1/sbarter/gamer/provision`, your launch URL (the page the app opens) |
| In-app flow | `POST /v1/sbarter/gamer/validate/in-app`, `POST /v1/sbarter/gamer/profile` |

For step-by-step implementation, start with your flow: [Redeem Flow](/redeem-flow/index.md) or [In-App Flow](/in-app-flow/index.md). Every endpoint with its scope is also in the [endpoint map](/flowcharts/index.md#endpoint-map).
