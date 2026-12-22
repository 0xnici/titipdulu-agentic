# TitipDulu Agentic

One dinner request, four home kitchens, one cross-kitchen cart, with your
consent. Live site: https://0xnici.github.io/titipdulu-agentic/

Agent manifest (copy this):
https://0xnici.github.io/titipdulu-agentic/agent-manifest.json

Demo video: https://youtu.be/MZw4-QQHPrY
Devpost submission: https://devpost.com/software/titipdulu-agentic

TitipDulu is a local shopping agent that coordinates four home kitchens
with the user's permission and works fully without an API key. After
explicit consent, the browser runtime loads the agent networks of four
peer kitchen sites, compares menus, prices, remaining slots, and ready
times from peer data, builds one cart inside the budget with a reason per
item and a subtotal per kitchen, and stops at confirmation before the
demo order site action.

## Structure

- `index.html`: main site, browser runtime, planner, cart, optional BYOK
- `agent-manifest.json`, `titipdulu.network.json`: public TitipDulu network
- `peers/dapur-sari/`, `peers/warung-bimo/`, `peers/rumah-laras/`,
  `peers/warung-tini/`: four peer sites, each with its own page,
  `agent-manifest.json`, and network JSON

## Run locally

Serve this folder with any static server, open `index.html`, click
"Ask the agent to compare", give consent, peers load, the planner builds
the cart, then confirm the demo order.

## Conformance

- [x] Public manifest naming the network, front agent, and definition
- [x] Data-only network definition JSON with public instructions
- [x] Browser runtime loads peers only after explicit consent
- [x] Peers run in the caller browser; a BYOK key is never sent to peers
- [x] Order site action runs only after explicit user confirmation,
      with a summary dialog and a cancel option
- [x] Full demo mode without a key; optional OpenAI-compatible BYOK
- [x] Public HTTPS hosting with CORS-enabled artifacts
- [x] Demo video under 2 minutes with English captions

Honest labels: the built-in demo planner uses transparent fixed rules,
not an LLM. BYOK is an optional path for a visitor's own model. Menu data
is demo data owned by this project. No real transaction takes place.
