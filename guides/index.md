# Integration Overview

> **Common to both flows.** This overview covers the [Redeem Flow](../redeem-flow/index.md) (web games in the Sbarter app) and the [In-App Flow](../in-app-flow/index.md) (your own app with account linking). If you know your flow, start on its page.

This section explains how a video game publisher connects its game services to Sbarter so players can link accounts, enter skill-based competitions, play contests in the publisher's game and receive results and rewards through Sbarter.

Sbarter owns the competition experience for skill-based contests with real stakes. The VGP owns the game, the game accounts and the authoritative game-server data. Players find, create, accept and join challenges or tournaments in the Sbarter app, including when they arrive through a link displayed inside the game.

## Integration Architecture

Sbarter provides the competition infrastructure while the Video Game Studio remains responsible for gameplay and authoritative game results.

The integration supports account linking initiated from either the Video Game or the Sbarter app.

![Sbarter Integration Architecture](./images/Sbarter_Integration_Architecture.png)

The diagram illustrates the main interactions between players, Sbarter and the Video Game Studio, from account linking through contests settlement.

For more technical details, see the
[Integration Architecture](/getting-started/architecture/).

## Integration lifecycle

| Stage | Player-facing experience | Sbarter responsibility | Publisher responsibility |
| --- | --- | --- | --- |
| 1. Account linking | Connect game identity with Sbarter identity | Registration, eligibility and binding | Identify the authenticated game account; participate in approved binding flow |
| 2. Discover and join | Browse and enter a 1v1 challenge or tournament | Discovery, rules, eligibility, stake and registration | Provide relevant game identity / skill data; optionally link from in-game UI |
| 3. Prepare the contest | Receive a contest-ready action | Pair participants, hold funds, create session request | Register / provision a game session for the identified players |
| 4. Play the contest | Open the publisher's game and play | Coordinate competition window and status | Run gameplay; record contest activity and authoritative result |
| 5. Determine outcome | View result and reward | Validate result, apply contest rules, settle | Submit contest result; support agreed recovery information if missing |

The published OpenAPI contracts currently specify the account-linking, game and challenge lookup, challenge-creation deep link, challenge-notification, session-registration, contest-result and web game launch interfaces. Certain interactions shown in the proposed Video Game integration journeys require additional contracts as they depend on publisher decisions. These are identified as **Under Development** below.

## API ownership and direction

| Operation | Flow | Direction | Published endpoint |
| --- | --- | --- | --- |
| Check credentials end to end | Both | Publisher → Sbarter | `GET /v1/auth/check` |
| Register a game session | Both | Sbarter → Publisher | `POST /v1/session` |
| Submit contest result | Both | Publisher → Sbarter | `POST /v1/webhooks/game-studio/match-result` |
| List games, challenge settings, active challenges and challenge types | Both | Publisher → Sbarter | `GET /v1/games`, `GET /v1/games/{gameUUID}/settings`, `GET /v1/challenges`, `GET /v1/challenges/types` |
| Open challenge creation from the game | Both | Publisher → Sbarter | `POST /v1/challenges/deeplink/generate` |
| Notify challenge creation, invitation, acceptance, opponent waiting and completion | Both | Sbarter → Publisher | `POST /v1/challenge/creation`, `/invite`, `/acceptance`, `/await-opponent`, `/completion` |
| Create or reuse a player account | Redeem | Sbarter → Publisher | `POST /v1/sbarter/gamer/provision` |
| Redeem a player's launch code | Redeem | Publisher → Sbarter | `POST /v1/game-launches/redeem` |
| Generate a linking deep link | In-app | Publisher → Sbarter | `POST /v1/linking/deeplink/generate` |
| Check linking status | In-app | Publisher → Sbarter | `POST /v1/linking/status` |
| Request user linking confirmation | In-app | Sbarter → Publisher | `POST /v1/sbarter/gamer/validate/in-app` |
| Complete a linking decision | In-app | Publisher → Sbarter | `POST /v1/linking/in-app/{requestId}` |
| Retrieve game-player profile | In-app | Sbarter → Publisher | `POST /v1/sbarter/gamer/profile` (not called in the current Level 3 flow) |

See **API Reference → Sbarter API** and **API Reference → Game Studio API** for the authoritative schemas, parameters, authentication and response definitions.

## Responsibility boundaries

**Sbarter controls:** player registration and identity verification; challenges, tournament brackets; stakes and reward-pool escrow.

**The publisher controls:** game-account identity, authentication in its game, playable contest implementation, fair matchmaking, ratings, dispute resolution, gameplay and trusted game-server contest results. Publishers may surface Sbarter links and messages inside their games, without recreating Sbarter's competition management functions.

## Integration Guides

**Redeem flow** ([overview](../redeem-flow/index.md))

- **[Web Game Launch](./web-game-launch/):** Games played inside the Sbarter app: player provisioning, match registration, launch codes and results.

**In-app flow** ([overview](../in-app-flow/index.md))

- **[Account Linking](./account-linking/):** Two generic onboarding journeys, published API mapping, conflict handling and open decisions.
- **[1v1 Challenge Integration](./one-v-one/):** Challenge creation, acceptance, contest creation, play, results and settlement.
- **[Tournament Integration](./tournaments/):** Registration, brackets, rounds, game launch and reward handling.
- **[Notifications & Deep Linking](./notifications/):** Deep links, challenge notifications and one-tap journeys between the app and game.

**Both flows**

- **[Game Results & Reconciliation](./game-results/):** Server-authoritative results, missing-result paths and recovery rules.

## Integration status and assumptions

| Area | Current documentation status |
| --- | --- |
| Published API operations in the table above | **Published contract**. Consult the OpenAPI reference before implementation. |
| Direct launch into an existing publisher contest - web games played in the Sbarter app | **Published contract**. See [Web Game Launch](./web-game-launch/). |
| Direct launch into an existing publisher contest - games played in the player's own copy of the game | **Under Development**. Proposed journey depends on publisher support. |
| Publisher in-game challenge notifications (creation, invitation, acceptance, opponent waiting, completion) | **Published contract**. See [Notifications & Deep Linking](./notifications/). |
| Contest-ready and tournament round notifications | **Under Development**. Requires agreed notification contract. |
| Linking from a Sbarter-first user | **Published contract**. The player types their game account id in the Sbarter app and confirms it inside the game through the in-app validation flow. |
| Player presence or login-window evidence for missing results | **Under Development**. Requires publisher confirmation and an agreed interface. |
| Reconciliation lookup if a result callback never arrives | **Under Development**. Requires a published recovery interface. |

> **Source and scope:** These guides map the account-onboarding and competition journey design flows to the currently published API contracts. The flows contain agreed product intentions, assumptions and items awaiting Video Game Studio confirmation. An item appearing in a flow does not imply that its API has already been implemented.

**Next:** the [Redeem Flow](../redeem-flow/index.md) or the [In-App Flow](../in-app-flow/index.md).
