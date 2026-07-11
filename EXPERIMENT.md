# Unchanged AI Town baseline

Recorded on 2026-07-11 (Asia/Shanghai) before any product customization.

## Scope and environment

- Approved upstream baseline: `7b242334bfbfef02f7718bded120d431e8f307df`.
- Final immutable provenance commit: `b40a34b428bf7fea53900e6bf9124e0296572f3d` on `codex/upstream-7b24233`.
- This record was committed as `509d7c8cfb0d47d7b3dc1602dcd342726c729e05` after merge `a4db75d` preserved the earlier sibling provenance commit `67ec555`; both provenance commits contain documentation only and descend directly from the same approved upstream baseline.
- Host: Darwin 27.0.0 arm64.
- Node.js: v24.13.0.
- npm: 11.8.0.
- The application source and configuration were not changed for this verification. This file is the only baseline artifact added.

## Dependency installation and static checks

Commands were run from this directory.

| Command | Exit | Exact result |
| --- | ---: | --- |
| `npm ci` | 0 | Added 749 packages and audited 750 packages in 58 seconds. npm reported 23 vulnerabilities: 2 low, 9 moderate, 11 high, and 1 critical. No audit fix was run because that would change the pinned baseline. |
| `npm test -- --runInBand` | 0 | 6 suites passed, 50 tests passed, 0 snapshots; Jest reported 1.875 seconds. Node printed its experimental VM Modules warning. |
| `npm run build` | 0 | TypeScript and Vite completed; 709 modules transformed and the build finished in 2.70 seconds. It warned that `caniuse-lite` is outdated and that the 1,085.95 kB JavaScript chunk exceeds 500 kB. |
| `npm run lint` | 2 | ESLint 8.42.0 rejected `.eslintrc.js`: `Unexpected top-level property "__esModule".` The unchanged file uses an ESM `export default`; no workaround or config edit was applied. |

## Native startup path selected

The selected path is the upstream, no-account **Docker Compose self-hosted Convex** path, with local Ollama as the default LLM. Convex Cloud was not selected because no authorized account/session was supplied, and this verification did not request credentials.

The upstream path is:

1. `docker compose up --build -d`
2. Generate an ephemeral admin key with `docker compose exec backend ./generate_admin_key.sh`.
3. Put `CONVEX_SELF_HOSTED_ADMIN_KEY` and `CONVEX_SELF_HOSTED_URL=http://127.0.0.1:3210` in `.env.local`.
4. Run `npm run predev`, then `npm run dev:backend` for deployment/logs.
5. For local inference, run Ollama with the upstream defaults (`llama3` chat and `mxbai-embed-large` embeddings) and set the Convex deployment's `OLLAMA_HOST` to `http://host.docker.internal:11434`.

Expected service URLs from the unchanged Compose file are:

- frontend: <http://localhost:5173>
- Convex backend: <http://localhost:3210>
- Convex HTTP API: <http://localhost:3211>
- Convex dashboard: <http://localhost:6791>

Compose accepts optional port/origin/backend variables including `PORT`, `SITE_PROXY_PORT`, `DASHBOARD_PORT`, `OLLAMA_PORT`, `URL_BASE`, `INSTANCE_NAME`, `INSTANCE_SECRET`, `CONVEX_RELEASE_VERSION_DEV`, `ACTIONS_USER_TIMEOUT_SECS`, and `DATABASE_URL`. None were set for this baseline attempt.

## Runtime verification result

Runtime verification could not be started in this environment:

- Docker CLI 29.6.1 and Docker Compose 5.3.0 are installed.
- `docker compose config --services` parsed the unchanged file and listed `backend`, `dashboard`, and `frontend`; Compose warned that the top-level `version` attribute is obsolete.
- The Docker daemon was unavailable at `unix:///Users/outou/Documents/.docker/run/docker.sock` (`connect: no such file or directory`).
- Ollama is not installed (`command not found`).

Because the daemon and local model runtime were unavailable, no containers or long-running services were launched, no admin key was generated, and no secrets were requested or exposed. The following interactive acceptance checks therefore remain **unverified**, not failed:

- original world loads in a browser;
- at least one agent moves and converses;
- pause and resume work;
- a human player joins through the upstream flow.

To complete the baseline interactively, start Docker Desktop (or another compatible daemon), install and start Ollama with the upstream models, follow the self-hosted sequence above, verify the four browser behaviors, and shut the Compose stack down afterward.

## Smallest evidence-gated theater slice

The next phase should change only enough native AI Town behavior to run the shared scenario. In the parent `open-improv-ai` checkout, that contract is at `experiments/shared/product-scenario.md`; it is intentionally not part of this standalone fork. The experiment must not import code from the root application or the WorldX fork.

1. Replace the default map data and spawn positions with one compact railway platform containing a public audience edge, a marked performance window, and fixed places for Maya, Ravi, Jun, and Coach Lin. Reuse the existing PixiJS tile-map and movement pipeline; do not add a new renderer.
2. Replace the default character descriptions with exactly the three performer cards and coach card from the shared protocol. Keep the existing sprites and vector-memory mechanism. The coach remains silent during performance.
3. Add a pre-scene role choice. Audience mode keeps the human off stage; Performer mode joins the human as Alex / 阿乐 through the native player-join path without taking control of an AI performer.
4. Add a pre-scene suggestion field limited to the five fixed bilingual values and persist its exact value with the scene. Add one free-text intervention entry point during performance and preserve the exact submitted text in the event/message record.
5. Add a bounded performance window: begin only after role and suggestion are set, expose elapsed time, target 180–300 seconds, reach one explicit ending state, then request Coach Lin's 60–120-word English or 100–220-character Chinese reflection from the captured performance transcript.
6. Capture timestamped role, suggestion, performer lines, intervention, ending, and reflection events so F1–F6 and latency can be evaluated with the shared run log.

### Pairwise-conversation hypothesis

The first runnable slice **will not replace AI Town's two-person `Conversation` model**. The unchanged model rejects participant counts other than two and owns pairwise movement, typing, message limits, memory, and agent operations. The smallest useful test is therefore a performance controller that schedules a sequence of pairwise exchanges inside the marked performance window, rotates the active pairing so Maya, Ravi, and Jun all contribute, and injects shared scene context (suggestion, recent transcript, intervention, remaining time, and ending objective) into each native pairwise prompt. This is sufficient to test whether visible handoffs plus shared context feel like an ensemble. Generalized three-person membership is gated on observed failures such as chronic exclusion, incoherent handoffs, or inability to incorporate the intervention; it is not part of the first slice.

## Evidence-based backlog, in gate order

| Gate | Smallest deliverable | Evidence to advance | Stop or defer condition |
| --- | --- | --- | --- |
| A1 | Deterministic theater map, four fixed AI characters, and fixed spawns | Build passes; browser capture shows readable platform and all four named characters | Do not design new art or generalized map tooling |
| A2 | Role and suggestion setup persisted before start | Focused tests plus capture/log prove assigned S1 role and exact suggestion | Do not add accounts, lobbies, or root-app session integration |
| A3 | Pairwise performance controller and intervention event | A diagnostic run includes all three performers and a causal response to exact free text | If pairwise handoffs fail, record the failure before considering ensemble-model replacement |
| A4 | Explicit ending and transcript-grounded coach reflection | Tests reject early/generic reflection; diagnostic run cites two actual moments | Do not let Coach Lin enter performer scheduling |
| A5 | Timestamped evidence export and protocol rehearsal | One non-standard diagnostic run can populate every F1–F6 row and timing field | Standard S1–S5 wait for authorized shared model and runnable Convex environment |
| A6 | Five standard runs plus native E1 memory/spatial run | Completed run logs, captures, pass counts, costs, and intrusion diff | Do not integrate with the current application or WorldX runtime |

## Known prerequisites and risks

- Interactive implementation verification still requires a working Docker daemon and a model path. Standard comparison additionally requires one authorized hosted model/version supported by both prototypes; Ollama-only evidence cannot be presented as the controlled head-to-head result.
- The existing lint failure (`Unexpected top-level property "__esModule"`) is baseline debt. Product changes should not silently rewrite lint configuration; report it separately while keeping tests and builds green.
- Bilingual fixed inputs and Coach Lin length rules must be validated explicitly because the upstream baseline is not a bilingual product flow.
- The map, controller, UI, prompts, event capture, and tests remain wholly inside this fork. There is no runtime dependency on `experiments/shared`, WorldX, or root workspace packages; shared documents are copied as requirements, not imported by code.
