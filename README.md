# Denis Misko

**English** · [Русский](README.ru.md) · [Telegram](https://t.me/tywebo) · [X](https://x.com/tyweboz) · [Changelog](CHANGELOG.md)

I use AI in my day-to-day work and build products with a team of agents. I design the tools and workflows they use to research markets, test game mechanics and ship software.

In GeoConsult, I tested whether a proposed venue could fit enough paying families into peak hours to justify a lease. In Byliny, I tested how much a player’s choice of heroes affects their chances of winning. For Edge Push, an agent handled the entire store release of my first Android app.

| [![Adaptive Agent Harness. How much product development can I delegate?](assets/en/lab-cover.jpg)](#adaptive-agent-harness) | [![Agent Control Plane. One board for multiple teams of AI agents](assets/en/plane-cover.jpg)](#agent-control-plane) |
| :--- | :--- |
| [Adaptive Agent Harness](#adaptive-agent-harness) · [Code](https://github.com/tywebo/adaptive-agent-harness) | [Agent Control Plane](#agent-control-plane) |
| [![GeoConsult. Can this business break even at this location?](assets/en/geo-cover.jpg)](#geoconsult) | [![Byliny. Build a deck by pairing heroes from Slavic folklore](assets/en/game-cover.jpg)](#byliny) |
| [GeoConsult](#geoconsult) | [Byliny](#byliny) |
| [![Trading Bot. Testing a trading system across asset classes](assets/en/trade-cover.jpg)](#trading-bot) | [![Edge Push. Android · RuStore](assets/en/edge-cover.jpg)](#edge-push) |
| [Trading Bot](#trading-bot) | [Edge Push](#edge-push) |

## Adaptive Agent Harness

### How much product development can I delegate?

I want to give a team of agents a product goal and the authority to pursue it. The team would research the problem, ship a solution, measure what changed and decide what to try next. Today I choose the audience, the priorities and whether to keep investing.

The limit I keep running into is my own time. Six agents can finish six assignments in parallel. If I have to reconstruct the decisions behind each one and catch every disagreement between them, all six end up waiting for me.

Harness is how I organize that work in Codex. One lead agent owns the outcome of an assignment. The lead checks earlier decisions, brings in specialists and integrates their work into a single version. An independent reviewer starts from the original request and tries to use the result. Anything the reviewer has to supply is work the team has left to me.

### How the team forms

I keep a library of **56 roles across seven disciplines**. The lead can use a specialist’s method directly or ask another agent for an independent judgment. Each role has a guide to the decisions it handles, the conditions under which its methods work and the tools to apply them.

| Discipline | A decision the team needs to make |
| --- | --- |
| Product and research | Which customer problem is worth testing? |
| Growth and commercial strategy | Who would pay, and under what conditions would the economics work? |
| Design and customer experience | Can someone complete the intended action unaided? |
| Data and domain expertise | Which observations are comparable, and how far can we take the conclusion? |
| Engineering and release | How do we ship a change while preserving existing behavior? |
| AI, knowledge and evaluation | What must the model know when it makes a decision, and how can we test it? |
| Harness development | Where did information get lost, and is the fix worth the cost? |

### What survives a handoff

Project memory holds the current version, source material, decisions and open questions. Each professional role keeps methods that might transfer across products. Shared rules govern handoffs, independent review and decisions that require my input.

I use three feedback loops to change how the next agent works.

- **External research.** A specialist finds a method, checks where it applies and tests it against our approach on the same tasks.
- **Retrospectives.** We study successful work too. If a specialist repeatedly reconstructs a missing assumption, the lead should include it in the next handoff.
- **Incidents.** We trace rework back to the first decision that caused it, change the method, tool or handoff, then replay the task. Material fixes get an independent review.

In **GeoConsult**, an analyst can challenge a request for a revenue forecast. When demand is unknown, the analyst uses prices and costs to calculate how many paying customers the business needs to break even, then asks whether the location could attract them. The numbers stay with that site. The distinction between capacity and demand belongs in the analyst’s guide. I also test the method on a business with actual sales, where substituting a theoretical estimate would make the answer worse.

In **Byliny**, I use a common product thread and six working threads for engineering, game design and balance, content, economy, growth and support, and interface design. When a hero’s ability changes, the designer specifies one turn where the effect should trigger and another where it should leave the outcome alone. Engineering tests both. The content team updates the cards against that version of the rule. In the playable build, we check whether a player can predict the outcome from the card.

### How I measure autonomy

My dashboard separates individual agent runs from the assignment a person actually needed completed.

| Question | What I track |
| --- | --- |
| Can I use the first version? | Confirmed usable first versions divided by all first versions delivered. I count missing deliveries separately. |
| Who catches mistakes? | Who first spotted the defect. A result with no feedback stays unclassified. |
| Did the fix hold? | How often a revision comes back with the same defect. |
| What did a usable result cost? | My interventions, elapsed time and token use across agents, reviews and retries, compared across work of similar difficulty and quality. |

### Why I kept v2

An agent could find a requirement, then drop it while simplifying a calculation or passing work to another role. I built v3 to test whether agents could spot that risk and choose a useful check without a hint from me.

In my first pilot the baseline passed every task. That left no room to measure improvement. I switched to real assignments with their original inputs and compared the versions on fresh tasks.

![On six fresh tasks, v2 passed six and v3 passed five. One grading decision could turn the result into a tie.](assets/en/harness.png)

On six fresh tasks, v2 passed all six and the full v3 passed five. The reviewer expected an extra explanation in one short answer. Accepting the shorter answer would tie the scores. Neither reading gave me a reason to switch. I want a team that handles more new work without losing capabilities or increasing the cost per usable result.

I can delegate research, implementation and testing of a specific change today. Before I hand over a larger part of development, I want to see the team catch more of the mistakes between disciplines on its own.

[Code and experiments](https://github.com/tywebo/adaptive-agent-harness) · The repository includes selected modules from both versions, an offline demo and a write-up of the experiments behind the decision.

## Agent Control Plane

### Where is the team waiting for me?

I designed Agent Control Plane (ACP) as a browser workspace for managing several AI teams remotely. I wanted to choose a model for each agent, including open models, and run the teams without installing Codex or Claude Code on my computer. The pilot focused on delegation, handoffs and decisions that stall work.

![A work item spans assignments. Each assignment can take several runs. The handoff records who acts next and which inputs they need.](assets/en/acp.png)

### One card keeps the entire history

A card represents one outcome. Specialists receive assignments under it, and each assignment can take several runs. A retry or a change of owner preserves the history. The status shows who has the work. A checklist can show that the research is complete while source verification is still open.

Each agent has a project role and a model provider. A handoff names the next role, the output, the required inputs and the condition for continuing. With automatic handoffs enabled, ACP finds the matching agent and records the new run and the completed handoff together. If the worker restarts and reads the event log again, the same handoff cannot start a second copy of the job.

I designed the knowledge base so another team could find a decision by subject months later without knowing the original card number or author. [See the six roles in the pilot](assets/acp.png).

### The dashboard changes what I do next

The dashboard counts a card once, on its first arrival at each stage. The history keeps every return and retry.

| Delay | What I check |
| --- | --- |
| Queue to assignment | Does the project have an agent with the right role? |
| Assignment to first run | Does the agent have model access and an available slot? |
| Run to response | Did it return work or ask a question? |
| Response to acceptance | Does the team need a reviewer or a missing input? |

A backlog of work awaiting review can look like a staffing shortage. If the team has a question for me, another agent will just join the queue.

ACP links every run back to its card and applies the model’s rate to provider-reported usage. Missing prices or usage remain unknown. The period is determined by the outcome date, so yesterday’s failed attempt counts toward today’s accepted result. The dashboard separates median costs for accepted, cancelled, failed and long-blocked work, suppressing medians for groups smaller than three.

A cheaper model can make a completed assignment more expensive if it generates more rework. Before switching a team, I check the handoff where the extra attempts started.

### What I kept using

I spent most of my time in Claude Code Desktop. I still ran some work through ACP Flow. ACP served as an MCP server, so agents could create a card, hand off a stage, attach an output and record acceptance from the chat.

That experience gave me a reason to keep the coordination layer and develop the same principles in Harness. A separate management interface still has to earn its place by helping someone make decisions across teams.

## GeoConsult

### Should I sign this lease?

A founder opening a first location has two decisions to make. Which business fits this site? Which site fits the business? I designed GeoConsult to connect neighborhood research to operating costs, capacity and the hours customers can actually attend.

I mapped 51 jobs a founder faces, from choosing a concept to deciding whether to keep a location open. I focused the product on the point before a lease commits the founder to fixed costs.

| Starting point | What the research should resolve |
| --- | --- |
| A business idea | Who might buy, what they do today and which demand assumption to test first |
| A vacant property | Which formats fit the catchment area and what would rule each one out |
| A business and a specific site | Whether enough customers can buy at the proposed price and fit into the available schedule |

The prototype covers the full research and review process for the third case. The calculator in the report lets the founder change rent, capacity and peak demand. [See the calculator screenshot](assets/geo.png).

### How the research changes the model

I mapped the customer’s choices separately from the founder’s. A neighboring business might compete for the same hour of a parent’s day, complement a visit or already offer the service under another name.

Agents group nearby businesses by travel time using OpenStreetMap. They cross-check map listings against Yandex Maps, business websites, price lists and booking pages. Reviews help explain why people return or drop out. Public construction records show how many homes have been completed. I model occupancy separately. Listings on Avito and business marketplaces give asking prices for space and equipment. An asking price is only one input to the cost model.

Each conclusion links to its sources and a calculation version. If two listings turn out to be one venue, the system reopens the competition analysis and the conclusions that depend on it. Travel times stay valid. A change in the number of occupied buildings forces a new audience estimate. The revised recommendation stays under review until those dependencies have been checked.

### A worked case in a residential development

We assessed a salt room for families with children in a residential development in Moscow. Customers would book timed sessions, often in packs of ten. My recommendation was to **defer a standalone lease**. The development was densely built, but peak-hour capacity made the required share of local families exceptionally high.

Some parents described renewing a pass. Others struggled to complete the sessions. That changed the calculation. A family willing to pay may still leave if it cannot book after school. An older listing also showed a salt room at a nearby children’s pool. We needed to check whether it still operated and whether the two services could share a site.

![Scenario for a family venue. Of about 1,392 reachable households, 634 would need to buy from this site. At half the market, 1,268 households would have to buy the service.](assets/en/geo.png)

| Assumption | Consequence for break-even |
| --- | --- |
| 7,800 apartments, 85% occupied, 35% with children, 60% within convenient reach | About 1,392 potential households |
| 10,828 visits per year, two ten-visit passes per family | At least 542 families if every booking fits |
| Eight seats and 60% of requests at peak times | Lost bookings raise the requirement to 634 families |
| The site captures half of all buyers | 1,268 of 1,392 families would have to buy a pass somewhere, roughly 91% of the reachable audience |

That 91% is a **threshold under the stated assumptions**. Actual demand was still unknown. We could not confirm a suitable listing on Avito. Equipment listed on Altera Invest offered a possible saving, but transport and installation added costs and cheaper equipment would not fill the schedule.

I would test paid bookings and repeat visits at convenient hours with an existing family center first. Those results would let the founder compare a shared venue with a dedicated site before committing to either.

## Byliny

### Can I return to a game without needing a guide?

I wanted a casual game I could pick up for 5–15 minutes with heroes I already knew. I also wanted to find out whether that kind of game could support a business without selling an advantage in combat.

Byliny are traditional Russian epic songs. My game brings their heroes together with characters from folk tales and classic literature. Prince Ivan and Koschei the Deathless can fight on the same side. Each hero brings a set of cards, so choosing a pair gives you a playable deck.

![The hero collection in the Russian-language prototype](assets/campaign.jpg)

### Three games that shaped the design

| What I liked or struggled with | My choice for Byliny |
| --- | --- |
| I enjoyed building teams in Marvel Strike Force. New teams made old favorites less useful, and guild commitments felt like a second job. | Keep the roster and team combinations. Let players set their own pace on a solo expedition. |
| After a break from Legends of Runeterra, I often copied a deck from a guide. In The Path of Champions, familiar cards evolved during a run. | Let players pick heroes to build the deck. Put upgrades along the route, so the same pair can play differently next time. |
| Slay the Spire made me plan several fights ahead. | Give the route a cost. Risk health for an upgrade or bypass a patrol to save strength for the final encounter. |

![A fork in the expedition route. The player chooses the next encounter.](assets/map.jpg)

### One hand for two heroes

Two heroes and two schools share a 16-card deck. Players draw five cards and can replace any of them once. Heroes from the same tale get a stronger opening single-target hit. Cross-story pairs can use a signature move to draw a partner’s card.

With Ivan and the Wolf, I can improve Arrow against a marked target or use Silver Trail to bring in another fighter. Upgrades reset when the run ends. I keep both heroes.

![The combat preview shows how much health the party would lose at the selected position.](assets/battle.jpg)

### How a new chapter reaches the player

I split production into six parallel workflows under one product plan. The constraint is that a new character, item or chapter must work with existing combat rules and saved games.

| Workflow | What it delivers |
| --- | --- |
| Game design and balance | Compare strategies from identical starting positions and give engineering a turn that demonstrates the rule. |
| Content production | Check sources and rights, then package the script, art, dialogue and links between heroes, moves and items in a versioned release. |
| Engineering | Integrate the rules and content, run automated playthroughs and open older saves. |
| Interface | Compare the preview of a player’s choice with the result on mobile and desktop. |
| Economy | Model reward pacing, production costs and options for funding each release. |
| Analytics and support | Trace where players stop and bring the issue to the team that can change it. |

For a hero, the content team ties each illustration, line of dialogue and ability description to a combat rule. For a chapter, it assembles routes, encounters and rewards. The item editor lets a writer see which hero receives a reward and what changes in the deck.

![Item workshop. The catalog is on the left, the editor in the center and the in-game reward on the right. Arrowhead gives Ivan a third Arrow.](assets/workshop.png)

The editor controls wording. The game engine calculates effects. Previews run separately from player saves. Engineering validates references and checks compatibility with old saves before replacing a version. The previous package remains available if a check fails.

### What the prototype can tell me

If one pair wins regardless of the choices made, players have little reason to collect a different team. I compared 196 lineups across 32,928 automated runs on the third route. After changing defense and team bonuses, I ran a separate comparison using the same 96 starts for each lineup.

| Wins across 96 matched starts | Before | After |
| --- | ---: | ---: |
| Ivan and the Tsar | 3 | 56 |
| Range across lineups | 3–96 | 25–87 |

The gap between the weakest and strongest lineups narrowed from 93 wins to 62. Several rules changed together, so I cannot attribute the 53 extra wins for Ivan and the Tsar to a single bonus.

My bet is that players will replay a chapter because a different pairing changes how they approach it. That would give each chapter more playtime for the same production effort. Before committing to regular releases, I need to see whether people come back voluntarily, try another strategy and spend enough on cosmetics to fund new chapters. Automated runs can show that a strategy works. Only players can tell me whether it is worth coming back for.

## Trading Bot

### What survives the move from crypto to equities?

I built the trading bot for myself. Trading my own account looked like the shortest path to revenue if the system could operate profitably within my risk limits. The goal is autonomous trading based on price and traded volume. I started by testing decisions on live Bitcoin data with virtual positions.

The hardest part is connecting a forecast to an order. The market can reach the target while an entry order is still waiting to fill. I need to reconstruct what the system knew, what it could have executed and exactly where the trade diverged from the plan.

![A selected winning simulation on a Sber equity futures contract. The chart follows 1,867 market ticks from order submission through exit.](assets/en/market.png)

*One simulated trade from an earlier version, selected to illustrate execution. The equity tests below use the underlying stock.*

### Why Bitcoin came first

I could automate BTC/USDT trading on Bybit, and public archives offered enough tick data to test the rules across different market conditions. The replay engine feeds trades in exchange order so the system can use only the information available at each decision.

### From market data to an executable plan

| Layer | What it contributes to the decision |
| --- | --- |
| Market analysis | Aggregate volume by price and identify phases across time horizons. A short-term breakout can still sit inside a weekly range. |
| Instrument statistics | Compare the duration, amplitude and volume of similar historical moves. |
| Scenarios | Connect areas of concentrated volume into possible paths. Track both the likelihood of reaching a level and the order in which the price must cross intermediate levels. |
| Planning | Set weekly scenarios, then define the daily entry trigger, target, time limit and invalidation condition. |
| Execution | Reconcile the plan with order and position state on each event. A cancelled order must stay cancelled even if the price later reaches its entry level. |
| Replay | Find the first divergence. Did the plan cover the move, permit an entry and leave enough time to fill? |

This is the architecture I am working toward. I test market labeling, planning and execution separately. Each version retains its settings and event sequence so I can compare a historical replay with the live stream.

### A better metric was not enough to promote a version

The automated A/B pipeline runs both candidates on the same ordered history. I set acceptance criteria in advance. It compares entries, missed moves, the fraction of a move captured and drawdown. A separate agent versed in the trading theory reviews charts and logs to check which rule the program actually applied.

In a 90-day comparison, changing the handoff from analysis to planning raised the share of significant moves with an entry from **55.3% to 80.6%**. But in the trades I examined, the old module still produced the final plan. The new version scored 8.35 out of 10 for adherence to the theory, below the 8.5 threshold. I kept it for comparison and left control of orders with the existing logic.

### What changed across asset classes

I’m rewriting much of the code for equities. Trading sessions and auctions give the market a different rhythm. Volume and price movements follow different distributions. A weekly threshold calibrated on Bitcoin detected a qualifying move in **zero of 12 weeks** of Sber stock data. Recalibrating it on the stock’s history identified four. The choice of threshold changed which opportunities the system could even see.

I then compared 1,477 forecasts across two historical periods. The system got better at estimating whether price would cross a level in both periods. In the second period it got worse at the sequence that matters to a trade — enter first, then reach the target before the stop. I left that estimate out of the order filter.

### Two ways to use the system

Alongside Bitcoin paper trading, I published signals through a free channel and a paid one. That let me test distribution and offer subscriptions while the user still made the trading decision.

Autonomous trading gives the program responsibility for execution. Before committing real capital, I want evidence that the full sequence of decisions holds up within the risk limits. Predicting a price level more accurately didn’t tell me whether a trade would reach its target before its stop.

## Edge Push

### A casual game for Android

I made my own version of a Windows game I played as a kid. It was my first Android app. An AI agent registered the developer account, prepared the store listing, submitted the build and handled the conversation with reviewers through publication.

[Get Edge Push on RuStore](https://www.rustore.ru/catalog/app/com.edgepush.game)

![Edge Push on Android](assets/edge.png)

## Contact

[Telegram @tywebo](https://t.me/tywebo) · [X @tyweboz](https://x.com/tyweboz)

I develop all six projects with AI agents using Adaptive Agent Harness. An agent also maintains this portfolio for GitHub and GitLab and updates its [changelog](CHANGELOG.md). I decide what to publish from private projects.
