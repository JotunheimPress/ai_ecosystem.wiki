# Pantheon AI Ecosystem wiki

**Pantheon AI Ecosystem** runs a local, self-hosted AI stack on one machine: shared GPU **backends**
(text, image and sound, decisions) behind one **router**, the **frontends** that use them, and a
dashboard for all of it. One command, `stack`, drives everything. Pantheon AI Ecosystem is the brand; the
repo is `ai-stack` and the command is `stack`. Releases: [`VERSION`](https://github.com/JotunheimPress/ai_ecosystem/blob/master/VERSION),
[changelog](https://github.com/JotunheimPress/ai_ecosystem/blob/master/CHANGELOG.md), `stack version`.

This wiki has two halves. The **user guide** is for running the stack. The **developer guide**
explains how it is built and points into the detailed notes (`CLAUDE.md` files) that sit next to
the code.

## User guide

| Page | What it covers |
|---|---|
| [Getting started](Getting-started) | Requirements, install, the first start, where models go |
| [Running the stack](Running-the-stack) | Start and stop, start at boot, status, gaming, logs |
| [The dashboard](The-dashboard) | Pantheon AI Ecosystem: workspaces, screens, actions, themes, LAN access |
| [Models](Models) | Text (KoboldCPP), image and sound (ComfyUI), decisions (Fortuna); downloads, verification, the VRAM planner |
| [Frontends](Frontends) | The apps that use the backends: installing, starting, ports, HTTPS |
| [Text on another machine](Text-on-another-machine) | Routing text to the Halo box with `stack route` |
| [Troubleshooting](Troubleshooting) | `stack doctor`, logs, and the problems seen so far |

## Developer guide

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | Containers, the `ai-net` network, the router, host profiles, state on disk |
| [The `stack` script](The-stack-script) | The registry, `status --json`, install and doctor, the boot unit |
| [Backends](Backends) | The KoboldCPP, ComfyUI, Fortuna and Postgres recipes and their quirks |
| [Adding your own frontend](Adding-your-own-frontend) | The standard a frontend meets to be added, updated and removed: its manifest and start script, whose folders are whose, migrations, the shared database, releases |
| [Frontend template](Frontend-template) | Starting a new frontend from `templates/frontend/`, and the contract every frontend keeps |
| [Oracle's text API](Oracle-s-text-API) | The stack's own text service: its API, what the engine can do, and moving an app off KoboldCPP's API |
| [Decision models](Decision-models) | An ongoing POC: moving apps' decisions from the LLM to Fortuna, how Whimsy, Cantinero and World Builder changed, and the pattern to follow |
| [Dashboard internals](Dashboard-internals) | stack-ui: pytincture/wapyt, BFFs, the action allowlist, the systemctl shim, themes |
| [Contributing](Contributing) | Branches and PRs, tests, the smoke test, rebuilding |
| [Playwright testing](Playwright-testing) | Browser smoke tests for the pytincture apps: running them, writing one, gotchas |

## Where else to look

- [`README.md`](https://github.com/JotunheimPress/ai_ecosystem/blob/master/README.md): the repo's front page.
- [`CLAUDE.md`](https://github.com/JotunheimPress/ai_ecosystem/blob/master/CLAUDE.md): the stack's full working notes. Each component has its own:
  [`router/`](https://github.com/JotunheimPress/ai_ecosystem/blob/master/router/CLAUDE.md), [`koboldcpp/`](https://github.com/JotunheimPress/ai_ecosystem/blob/master/koboldcpp/CLAUDE.md),
  [`comfyui/`](https://github.com/JotunheimPress/ai_ecosystem/blob/master/comfyui/CLAUDE.md), [`fortuna/`](https://github.com/JotunheimPress/ai_ecosystem/blob/master/fortuna/CLAUDE.md),
  [`stack-ui/`](https://github.com/JotunheimPress/ai_ecosystem/blob/master/stack-ui/CLAUDE.md).
- Install guides: [`koboldcpp/INSTALL.md`](https://github.com/JotunheimPress/ai_ecosystem/blob/master/koboldcpp/INSTALL.md),
  [`comfyui/INSTALL.md`](https://github.com/JotunheimPress/ai_ecosystem/blob/master/comfyui/INSTALL.md).
- Plans: [`HALO_PLAN.md`](https://github.com/JotunheimPress/ai_ecosystem/blob/master/HALO_PLAN.md) (the AMD Halo box), [`STACK_UI_PLAN.md`](https://github.com/JotunheimPress/ai_ecosystem/blob/master/STACK_UI_PLAN.md).

When a wiki page and a `CLAUDE.md` disagree, the `CLAUDE.md` is the one kept current with the
code; please fix the wiki page.
