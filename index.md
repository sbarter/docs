---
navigation:
  actions:
    hide: true

markdown:
  toc:
    hide: true
  lastUpdatedBlock:
    hide: true
---
<div class="sbarter-hero">

  <div class="sbarter-hero__inner">

    <div class="sbarter-hero__media">
      <img
        src="./images/Phone-new.png"
        alt="Sbarter mobile application"
      />
    </div>

    <div class="sbarter-hero__content">
      <div class="sbarter-hero__eyebrow">
        Sbarter for Developers
      </div>

      <h1>
        Build skill-based competition into your game
      </h1>

      <p class="sbarter-hero__lead">
        Integrate your video game with Sbarter's
        skill-based competition platform.
        Run your web game inside the Sbarter app,
        or link players from your own app or PC game.
        Register game sessions and submit authoritative contest results,
        while Sbarter manages the competition experience.
      </p>

      <div class="sbarter-hero__actions">
        <a class="sbarter-btn sbarter-btn--primary"
           href="/getting-started/quickstart.md">
          Choose your flow
        </a>

        <a class="sbarter-btn sbarter-btn--secondary"
           href="/flowcharts/">
          Flowcharts
        </a>
      </div>
    </div>
  </div>
</div>
Connect your video game to Sbarter so players can enter skill-based challenges and tournaments, play your game, and receive competition results and settlements through Sbarter.


**Your studio runs the game. Sbarter manages the competition experience.**

## Choose your flow

Sbarter integrates games in one of two flows. Pick yours first; each flow has its own steps, guides, flowchart and API groups.

{% cards %}
  {% card title="Redeem flow: web games in the Sbarter app" to="./redeem-flow/index.md" %}
    Your game runs in a WebView inside the Sbarter app. Sbarter creates the player's account at your studio; a one-time launch code with PKCE, redeemed by your backend, tells you who plays. No account linking.

    **Start the redeem flow →**
  {% /card %}
  {% card title="In-app flow: your own app with account linking" to="./in-app-flow/index.md" %}
    Players play in your own app or PC game with the account they already have. They link it to Sbarter once, from the Sbarter app or from your game, then play challenges and tournaments.

    **Start the in-app flow →**
  {% /card %}
  {% card title="Not sure? Compare the flows" to="./getting-started/quickstart.md" %}
    A side-by-side comparison, plus the steps every studio follows: onboarding, credentials, sandbox and results.

    **Compare the flows →**
  {% /card %}
{% /cards %}

## How the integration works

Sbarter handles the competition lifecycle while your game remains the authoritative source for gameplay and game-server contest results.

| Stage | Sbarter | Video Game Studio |
| --- | --- | --- |
| **1. Identify players** | Redeem flow: creates the player's account at your studio. In-app flow: connects a Sbarter player to a game account | Redeem flow: keeps the provisioned account. In-app flow: identifies and validates the game account |
| **2. Enter competitions** | Manages eligibility, challenges, tournaments and stake | Supplies relevant player and game information |
| **3. Prepare contests** | Determines the opponents and requests a session | Registers or provisions the game session |
| **4. Play and report** | Coordinates competition status and evaluates outcomes | Runs gameplay and supplies authoritative results |
| **5. Complete the contest** | Applies competition rules and settles outcomes | Supports agreed exception-handling and reconciliation mechanisms |

[See the integration architecture →](./getting-started/architecture.md)

## Your first integration

Follow this sequence to get from technical onboarding to a first end-to-end test.

1. **Choose your flow.** Redeem flow for a web game in the Sbarter app, in-app flow for your own app or PC game. [Choose your flow →](./getting-started/quickstart.md)
2. **Understand the integration model.** Review system responsibilities and the communication direction of each API. [Integration Architecture →](./getting-started/architecture.md)
3. **Set up authentication.** Obtain the relevant credentials and understand how requests are authenticated. [Authentication & Credentials →](./getting-started/authentication.md)
4. **Follow your flow end to end.** Provision, launch and redeem ([Redeem Flow →](./redeem-flow/index.md)), or link accounts and register sessions ([In-App Flow →](./in-app-flow/index.md)), then report the result.

## Two APIs, two responsibilities

{% cards %}
  {% card title="Sbarter API" to="./server.yaml" %}
    **Hosted by Sbarter · Called by the Video Game Studio**

    Includes contest-result submission (both flows), launch-code redemption (redeem flow) and account-linking operations (in-app flow). Endpoints are grouped by flow.

    **View Sbarter API →**
  {% /card %}
  {% card title="Game Studio API" to="./client.yaml" %}
    **Hosted by the Video Game Studio · Called by Sbarter**

    Includes session registration (both flows), player provisioning and the launch page (redeem flow), and in-game linking validation (in-app flow). These are the endpoints your studio implements, grouped by flow.

    **View Game Studio API →**
  {% /card %}
{% /cards %}

## Design for real player journeys

The technical contracts fit into an end-to-end experience. Use the guides to understand what happens before, during and after a contest, including cases where a result is missing or a player does not participate.

{% cards %}
  {% card title="Web game launch (redeem flow)" to="./guides/web-game-launch.md" %}
    Provisioning, match registration, launch code and PKCE, redeem, and results with no redeem, no result.
  {% /card %}
  {% card title="Account linking (in-app flow)" to="./guides/account-linking.md" %}
    See both the game-first and Sbarter-first account-binding journeys.
  {% /card %}
  {% card title="1v1 challenges (in-app flow)" to="./guides/one-v-one.md" %}
    Understand acceptance, contest preparation, game launch and settlement.
  {% /card %}
  {% card title="Tournaments (in-app flow)" to="./guides/tournaments.md" %}
    Follow registration, brackets, individual rounds and reward distribution.
  {% /card %}
  {% card title="Results and recovery (both flows)" to="./guides/game-results.md" %}
    Learn about authoritative results, incomplete sessions and exceptional outcomes.
  {% /card %}
{% /cards %}


## Build and operate reliably

Review [Security & Operations](./operations/index.md) for authentication, request handling and operational considerations. Before release, use [Testing & Releases](./testing/index.md) to plan integration validation and rollout.
