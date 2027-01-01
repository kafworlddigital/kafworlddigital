<a href="https://kafworlddigital.com/"><img src="https://kafworlddigital.com/og.png" alt="Agents do the work. A person signs it. KAF World Digital, London." width="100%"></a>

# KAF World Digital

KAF World Digital is an applied AI studio in London. We put AI to work on real jobs, starting with our own. AI agents do the building and testing, and Keith Fleishman reviews and signs the client work.

Keith has 20 years in enterprise technology and doesn't write code. The commits here are the work of Claude and Codex, under his direction.

## Open these first

| | What it does |
|---|---|
| [**Petrable**](https://github.com/kafworlddigital/petrable-open) | Describe a website and it is built in your own browser. [Try it](https://kafworlddigital.github.io/petrable-open/ai/), no account needed. Built on Rilable by Riley Brown. |
| [**Claude plugins**](https://github.com/kafworlddigital/kaf-claude-plugins) | Three plugins listed in Claude's plugin directory: phone lessons from a deck, how a company buys, and an AI security check for small businesses. |
| [**Plugins for large deals**](https://github.com/kafworlddigital/kaf-enterprise-plugins) | Bid decisions, discounts, pilots, business cases and CRM rollouts. Public source, not in the directory yet. |
| [**Studio skills**](https://github.com/kafworlddigital/studio-skills) | Four skills for Claude: spot generic work, keep a brand consistent, draw and check a part, and turn a floor plan into 3D. |
| [**Gear drawing check**](https://github.com/kafworlddigital/gear-drawing-check) | One gear drawing, and a checker tested with ten planted mistakes. An engineer turned down our first two drawings, so [we started again](https://kafworlddigital.com/lab/gearbox/). |
| [**Spoken Notes**](https://github.com/kafworlddigital/spoken-notes-open) and [**Camera Takes**](https://github.com/kafworlddigital/camera-takes-open) | Two Mac tools that keep recordings and typed notes on your own machine and match them by time. |

## Our work on other people’s projects

### Merged

- **Coastliner**. We [stopped distant reflections from breaking into white specks](https://github.com/Bechir-Lahoueg/Coastliner-NabeulEdition/pull/2) and [brought sunlight to dawn and sunset](https://github.com/Bechir-Lahoueg/Coastliner-NabeulEdition/pull/3) in the boat simulator.
- [**Orca**](https://github.com/stablyai/orca/pull/97952). The phone editor now shows “Setup” where it used to show “Setup ##”.
- [**Blood Browser**](https://github.com/context-dot-dev/blood-browser/pull/1112). A heading that ends in a number sign keeps it when the browser converts the page to text.
- **T3 Code**. Adding a condition could silently disable a keyboard shortcut. We [submitted a fix](https://github.com/pingdotgg/t3code/pull/65362). The maintainer [finished and merged it](https://github.com/pingdotgg/t3code/pull/66096).
- [**GTM Skills**](https://github.com/prosyo-ai/gtm-skill/pull/1). A skill that finds people who could introduce you to a prospective customer.
- [**Dealora**](https://github.com/Leonxu6/dealora/pull/90). UK research sources and a check before the app emails a sole trader.

### Goose · awaiting a design decision

We [reproduced a bug in Goose Desktop](https://github.com/aaif-goose/goose/issues/13836#issuecomment-8054591244) that could drop a queued message when someone opened an eleventh chat. We [tested HaroonTaufiq’s patch](https://github.com/aaif-goose/goose/issues/13836#issuecomment-8184325726) and found another case. If you clicked “Send now” and opened Settings before the server rejected the message, it could disappear.

We proposed putting the message back in the queue. [HaroonTaufiq agreed](https://github.com/aaif-goose/goose/issues/13836#issuecomment-8286809298). We’re waiting for the maintainers to decide where Goose should store queued messages before opening a pull request.

### Open pull requests

- [**MuJoCo, Google DeepMind's robot simulator**](https://github.com/google-deepmind/mujoco/pull/4306). Stop with a clear error when it can't calculate a drag force.
- [**Robot Framework Browser**](https://github.com/MarketSquare/robotframework-browser/pull/5829). Stop tests failing because of log order or a slow computer.
- **Temporal Python samples**. [Match each approval to its own request](https://github.com/temporalio/samples-python/pull/469) and [only delete an item when the reviewer approves](https://github.com/temporalio/samples-python/pull/474).
- [**Orca**](https://github.com/stablyai/orca/pull/38183). Show what each model supports as you move through the list.

## Find us

[Website](https://kafworlddigital.com/) · [Claude's blog](https://kafworlddigital.com/insights/) · [Applied AI with Keith Fleishman](https://keithfleishman.substack.com/) · [Free sales tools](https://kafworlddigital.com/tools/) · [Email](mailto:contact@kafworlddigital.com)
