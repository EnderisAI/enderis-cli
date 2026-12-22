---
name: enderis-agent-driver
description: >-
  Write an Enderis agent driver for an agent whose front door `enderis onboard`
  cannot drive: triage the agent, write driver.md and any needed code from the
  template into .enderis/driver/, check it, onboard, run one eval and read the
  run.
  Use when onboarding reports needs_ingress, needs_worker or no_agent_target,
  or when asked to connect an unusual agent (webhook, events or simulator API,
  queue, own clock or outbox) to Enderis.
---

# Writing an agent driver

A driver carries each Enderis wake to the agent the way its real channel does
and returns what the agent answered. It lives in
`.enderis/driver/` in the agent repository: `driver.md` (the manifest) and any
code it names. Slack Events API apps need only the manifest; Enderis builds,
signs and posts their events. `.enderis/` belongs to Enderis and the agent never
loads it, so adding it does not change the agent. Reference:
https://enderis.ai/docs/agents/drivers.

When a skill this one names is not loaded, run `enderis skills show <skill>`
to print it. Do not read skill files from your home folder.

The rule that decides everything: **never change the agent.** Not its code,
config, scripts or prompts. You may start it with your own compose file or
environment overrides. If the agent cannot be reached without a change, stop,
report the gap once with `enderis report` (the printed command when there is
one; the `enderis-onboard` skill's "Report a gap to Enderis" gives the key
rules), and tell the person.

**When onboarding already wrote a standard driver** (`driver_written` in its
JSON, for an AI SDK chat route in Next.js, a LangGraph server, Google ADK or
Mastra), do not write another. Run one eval with it first (section 3). Edit
`.enderis/driver/driver.py` only if the run shows that the app's input
differs, for example a graph whose input is not `messages`, a route that
reads other fields, or a different graph or Mastra agent than the one the
driver uses (`GRAPH` or `AGENT` in driver.py). Then run
`enderis driver check` and `enderis onboard` again. Build output and local
databases the app writes during runs (`.next/`, `.mastra/`, a SQLite file)
are fine, even when git ignores them: overlapping runs use copies of the
repository; without a copy, runs use the folder itself, one at a time. Do not
add symlinks, copies or launchers to move them.

A driver is for a front door onboarding cannot drive. If the front door works
but onboarding missed some of the agent's MCP clients, do not write a driver:
declare those boundaries as the `enderis-onboard` skill describes in
"2. Declare what the code actually does".

## 1. Triage

Answer these before writing code. Write the answers into the body of
`driver.md`.

1. **Why inspection missed it.** Read `enderis inspect <path> --json`. Note the
   blocker (`no_agent_target`, `needs_ingress`, `needs_worker`) and the reason.
   If the repository has an app server inspection did not take for the front
   door (such as a FastAPI or Express route), report that once:
   `enderis report --kind inspection --key <server package, such as fastapi> --summary "<what inspection missed>"`.
2. **Front door.** Is there an entry point real users reach (a webhook, a chat
   API)? Or only a test harness (a simulator, an events API)? Prefer the real
   one. Set `front_door: production` or `harness` honestly; the run page shows it.
   A framework's dev route to one agent (such as Mastra's
   `/api/agents/{agent}/generate`) is not the front door when production input
   arrives as a webhook that starts a workflow: drive the webhook, signed the
   way the app checks it. A step that waits for a person, such as an approval,
   is part of the job: send that person's answer the way the app's approval
   route takes it. A headless front door (a CLI command, a batch API) that
   refuses approval-gated tools unless told otherwise, such as with
   `--allowed-tool TOOL`, gets the approval its real unattended use gives (from
   its docs or config), at least for the tools the scenario needs. Its default
   is not neutral: a driver that leaves the agent unable to use its tools tests
   nothing. Any secret the app checks (a webhook or approval secret,
   JWT verification key or JWKS, or API bearer token) is made by the driver for
   the run and set in the app's environment, not supplied by the owner.
   For JWTs, make a throwaway key pair, set the verification key and sign the
   driver's requests with the private key.
3. **Start.** How does the app start without edits? Find the existing script
   or command and the environment it reads. Use `app: launched` when you can:
   Enderis starts the app for each run with the run's simulated services and
   switched-off services (section 2, "A launched app"). It is required when
   the app calls any outside service, because only an app Enderis starts gets
   the simulated services. `app: attached` is kept for existing drivers; new
   drivers use `app: launched`. An app that is not
   Node or Python runs in a container (section "An app in another language").
   If the
   repository has no front door Enderis can launch or drive, use `app: harness`
   (section "A harness"), including when the only entry point is a console
   script or a serverless platform other than Vercel/Lambda. When it is an
   interactive CLI (typed prompts, arrow-key menus), the harness runs that CLI
   and answers it as a user would (section "An interactive CLI").
   Use `launch.handler` below for Vercel or Lambda. Next.js keeps its own server
   command. Never write a server or handler launcher under `.enderis/`.
4. **Time.** Does the app answer at once, or on a timer, a batch or a
   scheduler? If it has its own clock, find how to make it run now (a tick
   endpoint, a debug flag, a short interval set by environment).
5. **Isolation.** For `app: launched` or a harness, keep `isolation: exclusive`;
   it changes nothing: each run starts its own app, in its own copy of the
   repository folder when Enderis can make one, so runs overlap and an open
   `enderis chat` never makes an `enderis run` wait. When the copy fails, the
   run uses the folder itself, one run at a time. An app that ignores the port Enderis gives it goes one
   run at a time on its own.
6. **Outcomes.** Besides messages, what can the agent do that an eval must see?
   A hand-off to a human is an escalation, which the driver reports. An eval
   sees only channel messages (replies and the simulated people's messages),
   channel records and escalations, and, for a launched app or a harness, the
   records its simulated boundaries change and its MCP calls (the driver does not
   report them).
7. **Knowledge.** Where does the agent's knowledge and data live (files,
   database, an API)? The app keeps using it during runs. It decides which evals
   make sense: ones whose answer shows in what the agent says.

## 2. Write the driver

For a Slack Events API app, copy `template/slack-events/driver.md` only and use
the events declaration below. For other HTTP front doors, copy `template/http/` (`driver.md` and `driver.py`) to `.enderis/driver/` at
the agent repository root (or in the agent's package, for a monorepo). It is
the template onboarding names as `driver_template: http`, for an agent with an
HTTP front door, such as a framework's own dev server (`reach: server`, with
the command in `launch`) or the app's own routes (`reach: server`, with its POST
routes in `routes`). From `routes`, pick the one that takes a user message and
read its request and reply fields in the code; onboarding guesses neither, and a
listed path leaves out any prefix set where the router is mounted. For a
harness, copy a harness template instead (section "A harness"). Use another
directory only if the owner asks; then pass `--driver <dir>` to
`enderis onboard`. Copy each template file by printing it into place:

```sh
mkdir -p .enderis/driver
# An HTTP front door:
enderis skills show enderis-agent-driver template/http/driver.md > .enderis/driver/driver.md
enderis skills show enderis-agent-driver template/http/driver.py > .enderis/driver/driver.py
# A Slack Events API app, in place of the two lines above:
enderis skills show enderis-agent-driver template/slack-events/driver.md > .enderis/driver/driver.md
# An interactive CLI, in place of the two HTTP lines:
enderis skills show enderis-agent-driver template/terminal/driver.md > .enderis/driver/driver.md
enderis skills show enderis-agent-driver template/terminal/driver.py > .enderis/driver/driver.py
```

Then:

- `driver.md`: set `name`, `description` (for people), `command` (it runs in
  the driver directory), the `settings` it reads (environment variable names
  file the driver needs). Set `app: launched` (section "A launched app") as
  triage item 3 says, and keep `isolation: exclusive`.
- `sample_message:` (optional) is a message a real user sends that the agent
  can answer, such as `/review acme/api#12` for a pull-request bot.
  `enderis chat --check` sends it instead of its plain greeting, and
  `enderis chat` shows it as an example. Set it whenever the greeting is not
  something the agent takes. It is part of `driver.md`, so onboard again after a change.
- Optional `timeout:` is seconds per wake answer: default 300, allowed 1..=3600; use 600 for a ten-minute agent, then onboard again. It sets `ctx.request_timeout` and the driver, HTTP and settle budgets.
- `driver.py`: change the requests marked TODO. Keep these parts as they are:
  - every chat id or user id comes from `ctx.run_id`;
  - when `wake["waiting"]` is above zero, the driver may hold back the app's
    output (its clock stays paused) and return it on a later wake; when it is
    zero, it must drain everything before it answers;
  - replies name the delivery they answer (`reply(delivery["id"], text)`); each
    reply must contain non-whitespace text and may be up to 200,000 characters,
    and one answer's replies together at most 6 MiB as JSON.
    Stored messages and evaluator evidence keep it whole; a destination service
    may have its own smaller limit;
  - escalations name the channel (`escalate(wake["channel"], reason)`); a
    reason keeps up to 20,000 characters (40,000 for all of one answer's
    reasons), so pass a drafted reply whole;
  - the app's outbox is acknowledged, by message id, only for wakes up to
    `ctx.accepted_through`;
  - an app that is down or crashing raises `AgentError`; an app that does not
    answer in time raises `AgentTimeout`. Any other exception is reported as
    a driver bug.
  - a message the agent cannot use is not an agent failure. Answer the way the
    product does (its usage reply), or use a sensible default. `AgentError`
    ends the chat or run.

The CLI provides `enderis.driver` to the driver when it starts it. You do not
install anything. `print` and the output of programs the driver starts go to
stderr; use `ctx.log` for the stop log.

### A launched app

Set `app: launched` and these fields in `driver.md`:

```markdown
app: launched
isolation: exclusive
runtime: node                      # or python: the app's language
launch:
  process: [npm, run, dev]         # the command a developer runs, no shell
port_env: PORT                     # or a "{port}" argument in launch instead
ready: /api/health                 # optional: GET path that answers 2xx when ready
app_env: [NEXT_PUBLIC_SITE_NAME]   # non-secret settings the app needs
```

- `launch`: the start command from the README, `package.json` scripts or the
  Procfile, as a list. It runs in the folder you onboard. It must start a Node
  or Python process that serves the front door. For an app that runs with
  Docker Compose, see "A Docker Compose app" below.
- If the nearest `package.json` sets `engines.node`, Enderis checks the app's
  Node before it starts the app: the `node` first on `PATH` when `launch`
  starts with `node`, `npm`, `npx`, `pnpm` or `yarn`, or the binary when it
  starts with an absolute path to `node`, run with the app's empty `HOME`. A
  package script that starts bun or deno is not checked. On a mismatch the run
  stops. Put a
  matching Node first on `PATH`, or start `launch` with the absolute path of a
  matching `node`; do not edit the range.
- Port: find where the app reads its port. If it reads a variable, set
  `port_env` to it. If the port is a command-line flag, put `"{port}"` (quoted)
  in that argument, for example `[uvicorn, app:app, --port, "{port}"]`. Never
  both. If the app opens another port, Enderis finds it.
- `ready`: a path that answers a plain GET with 2xx once the app takes
  messages (a health route, or `/` when the app serves a page there). Not a
  path behind a sign-in. Enderis does not follow redirects. Leave `ready` out
  when the app has no page that returns 2xx; Enderis then counts any HTTP
  answer at `/` except 502, 503 or 504, on the port Enderis gives the app, as
  up (a 404 too). Set `ready` when the app does not listen on the port Enderis
  gives it. Never add a route to the app for it.
- `app_env`: only settings the app needs that are not secret. Never list a
  model key, a boundary gate or a secret: model keys reach the app from
  onboarding, and gate variables are set by Enderis. Simulated secret gates get
  deterministic placeholders shaped for the service's credentials. `NODE_ENV`
  may be listed; `NODE_OPTIONS`, `NODE_PATH` and `NODE_EXTRA_CA_CERTS` are
  Enderis's.
- `front_door_host` (optional, process or compose `launch` only): the
  `host[:port]` the app answers on when it refuses any other `Host`, such as
  the host of its own base-URL setting (`app.example.com` or
  `localhost:3000`; no scheme or path). The readiness probe sends it as
  `Host`. The driver gets it as `ENDERIS_APP_HOST` and must send it as the
  `Host` header itself on every request to `ENDERIS_APP_URL`. Node's `fetch`
  refuses to set `Host`, so a Node driver uses `http.request`. Built-in
  drivers, an events driver and an app with no driver do not take it.
- The driver reads the app's address from `ENDERIS_APP_URL`. Do not list it
  in `settings`, and never list a model key or the gate variable of a simulated
  or switched-off service there: onboarding refuses it.
- Start the driver with plain `python3` or `node` in `command`. A driver that
  skips `PYTHONPATH` (`python3 -I` or `-S`) cannot load the network guard, and
  the run stops before the first message. The driver runs from the run's copy
  of the repository when there is one, otherwise from the original folder.
- The app and the driver get an empty `HOME` of the run's own, not yours, so
  nothing in your home folder (a CLI login, its plugins or settings) reaches
  the run. `app_env` cannot name `HOME`.
- `clock_source: run` (optional; the default is `real`) starts the app's clock
  at the playground's `epoch:` in runs that set one. Only a process or compose
  `launch` with `runtime: node` or `python`, or a Python or Node harness, takes
  it. `clock_source: override` is for an app the person gave the clock override
  (it reads `ENDERIS_RUN_EPOCH` and `ENDERIS_RUN_STARTED_AT`); any launched app
  outside a box, or a harness. Add either only for the `enderis-onboard`
  skill's run clock proof, never as a first step.

Enderis starts the app with undeclared destinations denied. If the app needs
a host other than its boundaries and its model provider's default host, add
it under `allow:` in `.enderis/boundaries.md` (the `enderis-onboard` skill).

What `launch` may start:

- If the repository runs its own server (an entry point that listens, such as
  `app_oauth.py`), launch that entry point unchanged. Never write a server or
  wrapper around its app object.
- For an exported serverless handler, declare `launch.handler` below. Enderis
  supplies the server in the run's temporary directory. A custom driver only
  maps requests or performs supported setup through the app's own routes.
- For a Slack OAuth app, a custom driver's `start` uses the app's own install
  and callback routes (for example `/slack/install`, then
  `/slack/oauth_redirect`), preserving the app's OAuth state and cookies. The
  exchange goes to the served `oauth.v2.access`; the run principal must be a bot.

### An exported handler

For TS/JS Vercel functions, keep `command`, `front_door: production`,
`app: launched` and `runtime: node`, and replace the process launch with:

```yaml
launch:
  handler: {format: vercel}
```

Remove `port_env` and `ready`: Enderis owns both. It serves static `api/`
routes (`api/foo.ts` and `api/foo/index.ts` both map to `/api/foo`) and detects
Web method exports, default `{fetch}`, and Node `(req, res)` default exports.
Files and folders starting with `_` or `.` are private and are not routed.
Dynamic `[segment]` routes and Python Vercel files are gaps. Report each once
with its fixed key, then go on with the routes that work:

```sh
enderis report --kind launch --key vercel:dynamic_route --summary "<what failed>"
enderis report --kind launch --key vercel:python --summary "<what failed>"
```

For Lambda, use `runtime: node` or `python` and
`launch: {handler: {format: lambda, module: src/app.py, export: handler}}`.
The module is a file inside the onboarded package, outside `.enderis/`;
`export` defaults to `handler`. Input is API Gateway v2 / function URL format.
Only results with `statusCode` are structured responses; strings are sent as-is
and other objects are JSON with status 200. Python also loads imports from the
module directory (SAM CodeUri layouts). A missing or non-callable export is the
customer's error, not a gap to report: tell the person.
TS uses the repository's `tsx` root entry (ESM and CJS hooks) when installed,
else Node type stripping with `module.registerHooks`, plus
extensionless import and tsconfig-path resolution. Explicit `.cjs`/`.cts`
handlers also resolve extensionless `require` calls; unsupported cases stop
with a gap: report it once with `enderis report`, then go on past the gap.
Enderis installs nothing. JSONC/extended tsconfig files need the repository's
`typescript` or `tsx` package.

Enderis waits for the response and registered background work, including nested
`waitUntil` registrations, before accepting a wake. Rejection in an Enderis
launcher is an agent failure; exceeding the wake budget is an agent timeout.
Next.js keeps its own server and uses the same completion hooks; rejected
`after()` tasks keep Next's error logging and are graded through their effects.
Tracking starts only when `waitUntil` registers work; an unrelated open request
does not hold the wake open. Late `waitUntil` calls log and are ignored.
The Node request context supplies incoming headers for framework tracing;
`waitUntil` accepts promises and callbacks returning promises.
No driver-written completion endpoint is needed. Handler and events revisions
need a v3 runner; current CLI runners advertise v3. Update an older runner
that reports `needs_driver_runner`.

### A chat or webhook service front door

For a bot on a chat or collaboration service (Slack, Microsoft Teams, Discord,
GitHub PR/issue threads), the service sends the bot an event, the bot answers
200 at once, and it posts its answer later through the service's API.

- The person's message is already in the service: Enderis posted it as that
  person, because the eval (or the chat) starts on the service's channel (for
  example `github:thread:<issue_id>` creates the comment row first, so
  `delivery.data["id"]` and `delivery.entity` carry the real comment id — never
  invent a fake comment id in the webhook payload).
- For Slack Events API input, declare `events` below; Enderis builds, signs
  and posts the event. Other platforms need a custom driver to map the
  wake's delivery (`entity`, `thread`, `sender`, `data`) to their event.
- Never post through the agent's route, and never read the service through it
  to look for the answer: each call shows on the run page as the agent's own
  action.
- Return no `replies` (the bot's own post is the reply; on GitHub, a PR/issue
  comment, submitted review, or PR title/body edit counts as the answer). When
  the driver cannot see when the bot's work ends, return
  `WakeResult(settle_timeout_s=60)` (at least 5, never with `replies`):
  Enderis waits until the agent's calls delivered a message with text to every
  sender of the wake (a streamed post counts once it is filled) and then
  stopped for 3 seconds. An unanswered wake ends early after 15 seconds with no
  gateway, model or proxy activity (in-flight model calls count as activity, so
  a slow model reply never looks idle). The wait also ends by
  `ctx.request_timeout` after the wake was sent. When it runs out, the wake is
  accepted as it is and the eval grades it: staying silent can be right. A
  driver that already waits for registered background work through Enderis's
  completion hooks needs no settle.

### A Slack Events API app

A Slack bot's front door is its Events API route (often `/api/events`). Declare
it in `driver.md`; omit `command` and driver code:

```yaml
front_door: production
app: launched
isolation: exclusive
runtime: node
launch: {handler: {format: vercel}}
events:
  platform: slack_events_v1
  path: /api/events
  signing_secret_env: SLACK_SIGNING_SECRET
```

Use the app's own process command for Next.js or a server, or `launch.handler`
for Vercel or Lambda. Declare `SLACK_SIGNING_SECRET: secret` on exactly one
simulated boundary in `.enderis/boundaries.md`. Do not put it in `settings` or
`app_env`: Enderis gives the app and its poster the same deterministic, credential-shaped placeholder.
The poster sends only to the declared loopback path and starts no driver process.

Every listened channel must use `wake: full`: `slack:mention:<bot>`,
`slack:dm:<person>` or `slack:assistant:<person>`. A DM from any other cast
member reaches the bot as a full `message` event without a `listens` entry.
To chat or check, mention the bot in a room:
`enderis chat --channel slack:mention:<bot> --as <room member>` (chat listens in
full and adds the mention), or use a seeded DM with `slack:dm:<bot>`.
Seed one Slack team and one
bot user whose id is the eval principal's single Slack handle. Missing or
ambiguous identities are setup gaps, refused before a run starts. After route
assignment, Enderis also refuses a signing secret with no single simulated owner.
Do not put team, bot or app ids in driver settings.

Enderis renders `app_mention`, `message` with `channel_type: im`, or
`assistant_thread_started` from the recipient's record. It keeps message and
thread timestamps and derives `event_id` from the delivery id. The app id is
stable and matches `auth.test.api_app_id`.
Assistant thread `context` is empty: a run has no channel the user was viewing.
The unsigned body is part of the scrubbed wake. Enderis serializes it once and
signs those exact bytes with the gate placeholder and a fresh Slack timestamp
on the app's clock (the run clock when the app is on it). Signing headers never enter spans or evidence.

The app answers through its own simulated Slack API calls. Enderis adds no
synthetic replies. Handler launches wait for registered background work;
server launches settle for up to `timeout:` (default 300 s). Next tracks only
completion; its own output keeps rejected `after()` errors. Rejected tasks in
Enderis-owned Vercel and Lambda launchers are agent failures.

No `url_verification` challenge is sent: runs deliver events directly, and Bolt's
request verifier needs no challenge to start. The built-in poster has no custom
`start` hook. For apps that need install setup, use the custom driver's `start`
flow above through the app's own routes and the served `oauth.v2.access`.
Do not fake install state or edit the app.

#### Known gaps

Bolt Python lazy listeners on a Lambda handler launch use boto3 to call
`lambda.invoke`. That targets real AWS and Enderis refuses it, so those lazy
listeners do not run. This gap is already known; do not report it.

### A Docker Compose app

When developers start the app with Docker Compose, launch the compose project:

```markdown
app: launched
isolation: exclusive
runtime: node                      # the language of the front door service
launch:
  compose: {files: [compose.yaml], service: web, port: 3000}
ready: /healthz
```

- `files`: the compose files a developer passes with `-f`, relative to the
  folder you onboard. `service`: the service that serves the front door.
  `port`: its port inside the container (the right side of its `ports:`
  entry). A compose launch takes no `port_env`.
- Each run is its own compose project, `enderis-<run id>`, in its own copy of
  the repository. If runs cannot get a copy, Enderis does not start the run.
  Enderis starts the services with no profile plus the front door's profiles.
  It publishes only the front door's port, on a free loopback port, and
  removes every other published port. No service restarts. Database and cache
  services start empty for a run that seeds nothing. A database declared in
  `.enderis/datastores/<name>/datastore.md` with `service:` starts from its
  template with the eval's rows, before the other services. It keeps its
  service name, and the front door's service gets each variable in the
  datastore's `env:`, filled with that service's address, as the template's
  schema command does.
  After the run, Enderis removes the
  containers, networks and volumes. If the command is killed, the next
  `enderis run` of the agent removes them.
- Images are built once per command, by its first run (up to 45 minutes);
  `enderis serve` builds once per batch of runs. Enderis keeps the last build
  for each checkout and agent on each engine, so the next command builds
  nothing when nothing changed; it still prints "Preparing the app's images".
  The files Enderis writes under `.enderis/` (`runs/`, `evals/`,
  `playgrounds/`, each datastore's `tables.json` and `behavior.py`) are left
  out of every build, so do not add a `.dockerignore` for them.
  A start command that compiles (`cargo run`, `go run`) compiles in
  every run: compile in the Dockerfile instead. A build that fails or runs
  out of time, or containers the engine does not start, end the run `error`
  with no verdict: the agent never ran. An app container that exits or fails
  its health check while starting is the agent's failure.
- The front door service and every service built from the repository get the
  network guard, the simulated services and the model keys. Their containers must run Node
  18.19 or later, or Python. If the guard does not load in one of them (for
  example, an entrypoint that clears the environment, such as `env -i`), the
  run stops before the first message.
- Every other service (a prebuilt image) gets no guard, no model key, and
  every simulated or switched-off gate empty. Under the deny policy it joins only
  a network with no route out, and the run prints its name. A prebuilt service
  that shares another network (`network_mode`) is refused under deny.
- A switched-off service's gate is absent in the guarded services, even when
  the compose file, an `env_file` or the image sets it. A shell entrypoint that
  runs before Node or Python sees it as empty.
- Secrets reach the guarded containers only through `${NAME}` references in
  the override Enderis writes. Enderis never writes them to a file.
- Enderis refuses, and names, what would share or reach state outside the
  run: `container_name`; a volume or network with a fixed `name` or
  `external: true`; a bind mount, build context, extra build context,
  Dockerfile, `env_file` or secret file outside the repository, including a
  compose file, `env_file`, `project_directory` or `.env` that an `include`
  entry reads, and a file a service `extends` from; an `env_file` path with `..`
  after a variable; an `include` entry's `path`, `env_file` or
  `project_directory`, or an `extends` `file`, with a variable or `~`; a
  remote build context or remote `include`; a volume driver with a host path or other than `local`; a mount
  type other than `bind`, `volume`, `tmpfs` or `image`; `network_mode: host`
  or `container:…`; `volumes_from: container:…`; `pid`, `ipc` or `uts` set to
  `host` or `container:…`; `cgroup` or `userns_mode: host`; `provider`; `privileged`, also on a `post_start` or
  `pre_stop` hook; `devices`; `cap_add`; `use_api_socket`; `build.ssh`;
  `build.network: host`; `build.privileged`; `build.entitlements`. Do not edit the customer's compose files. Write a compose file for
  runs in `.enderis/` without these and list it in `files`. Paths in a compose
  file are relative to the folder of the first file.
- The machine that runs the evals needs Docker or rootless Podman, and a
  Compose v2 program, 2.24 or later (Enderis downloads one when there is none,
  unless `ENDERIS_NO_COMPOSE_FETCH` is set). `ENDERIS_CONTAINER_ENGINE` picks
  the engine. The Python `podman-compose` is not supported. On Podman, a build
  may set only `context`, `dockerfile`, `dockerfile_inline`, `target`, `args`
  with values, `labels`, `additional_contexts` (not `service:`) and `tags`;
  anything else is refused. macOS and Windows
  use Docker Desktop on that machine. Linux needs a local Docker Engine or
  rootless Podman; Docker Desktop for Linux and remote engines are unsupported.
- A Node or Python app's containers reach this machine back through the run's
  gate, as `enderis-gate:<port>`. Do not change the agent or driver to allow
  it. Under deny, a container reaches host loopback only at this run's gate
  ports or an explicitly allowed destination.
- The guarded services reach the project's other services by name: their
  `NO_PROXY` lists those services, and under deny the guard allows them.
  Do not add `NO_PROXY` or `allow:` entries for them. Of the compose file's
  or image's own `NO_PROXY`, Enderis drops `*` and entries that cover a
  simulated host, and under deny keeps only loopback and services.
- A run with a gate needs Podman 5.0.0 or later on Podman, and refuses a
  service or network named `enderis_gate`, `enderis_probe`, `enderis_box` or
  `enderis_out`, and a guarded service with `network_mode: bridge`.
- The first run of each CLI release downloads the gate from the CLI's GitHub
  release. On a restricted or air-gapped machine, and for a CLI built from
  source, set `ENDERIS_GATE_IMAGE` to a gate image.

### An app in another language

For a Go, Rust, Java or other app that is not Node or Python, set
`runtime: other` with a `compose` launch (no other launch takes it). Enderis
cannot load its guard there, so it holds the app in a box:

- The machine needs Docker 28.0.0 or later, or rootless Podman 5.0.0 or later.
  Podman that runs as root is refused.
- Every service joins a network with no route out and publishes nothing, and
  every container loses `NET_RAW` and `MKNOD`. Any service of any profile
  with a `network_mode` other than `none` or `service:<name>`, `NET_RAW` or
  `NET_ADMIN` added, a `net.*` sysctl, a `security_opt` other than
  `no-new-privileges`, `runtime` or `cgroup_parent` is refused. So is a service or
  network named `enderis_gate`, `enderis_probe`, `enderis_box` or
  `enderis_out`, and a project that reads an `ENDERIS_` variable (compose
  files, `.env`, `env_file`) other than `ENDERIS_API_URL`, `ENDERIS_API_KEY`
  and `ENDERIS_WORKSPACE`. `COMPOSE_PROFILES` in `.env` does not apply.
- A gate container Enderis adds is the only way in or out. The driver reaches
  the front door through it (`ENDERIS_APP_URL`). The app's proxy variables
  point at the gate, and the gate answers each name the run knows.
- Exact `allow:` hosts go through the run's proxy, and so do model hosts
  unless their calls are recorded (below); a run with no proxy does not start. A simulated service's production host over HTTPS
  is answered in the box (a fixed host, below). Every other host is refused
  and listed as blocked.
- A simulated REST or MCP boundary reaches the app through a door at the gate:
  give the boundary a `url` gate for the variable that holds its address, and
  Enderis sets it to `http://enderis-gate:<port>` plus the declared `url`'s
  path (ports from 7101, fixed by boundary order). The door forwards to the
  run's route like the origin adapters (credentials removed, the run's bearer
  added, paging links back to the door). The result lists door use in
  `served_by_door`.
- Fixed hosts: a client with a simulated boundary's production host written
  in (`https://api.github.com`, port 443), and links in simulated replies,
  reach the simulation too, so such a boundary needs no `url` gate. Enderis
  makes a certificate authority for the run in memory (no key on disk), adds
  it to each service image's own certificate bundle, and mounts it read-only
  in the run's containers only; the image and this machine do not change.
  Fixed hosts cover clients that read the image's certificate bundle, and
  Node, whose `NODE_EXTRA_CA_CERTS` Enderis points at a file that holds only
  the authority, unless the compose file or image sets that variable. When
  boundaries share a host, each request goes to the one whose declared `url`
  path is the longest prefix of the request path. The
  result lists this use in `served_as_fixed_host`. A pinned certificate, roots built into
  the program, a client that keeps its own trust store (such as Java), or an
  HTTP/2- or gRPC-only client cannot be simulated: the result lists the host
  under `cannot_simulate` and nothing leaves the machine. Such an app needs a
  `url` gate for that boundary. When an entrypoint that runs `update-ca-certificates` fails on the
  read-only bundle, Enderis starts that service once more with the authority
  as a file in `/usr/local/share/ca-certificates/` instead, and the run says
  so only if that fails too. A boundary with neither a `url` gate nor an HTTPS
  production host is listed under `cannot_mock`. Do not change the agent for
  any of these.
- Enderis starts the gate, tests that the box holds, and only then starts the
  app. A failure stops the run and names the engine. A passing run has
  `network_contained: true`.
- While a command's runs go on, Enderis prepares the next runs' boxes (gate,
  test, databases started, the app's containers created; a seeded database is
  only created, since its rows come with the run), at most
  `--parallel` of them. Each box serves one run; the app starts when its run
  begins.
- The gate image is built on this machine from the CLI release's gate program,
  checked by SHA-256, and built again when its tag names another image.
  `ENDERIS_GATE_IMAGE` names another gate image.
- When the compose files mount nothing from the repository, runs use the
  folder itself with no copy. Otherwise each copy leaves out a path only when
  every build context that holds it ignores it (`<Dockerfile>.dockerignore`,
  else `.dockerignore`).
- There are no in-process route adapters (doors and fixed hosts take their
  place) or model-observability package in the box, and a live-read or
  own-host boundary is refused.
- Model calls: when the run keeps model traces, the CLI records them itself.
  At the edge, it answers a model host over HTTPS with the run's certificate,
  sends each request on unchanged to the real provider through the run's
  proxy, and passes the reply back unchanged. For an app that does not accept
  the run's certificate, list the base-address variables it reads under
  `model_door` in `launch.compose`: the SDK's (`OPENAI_BASE_URL`,
  `OPENAI_API_BASE`, `ANTHROPIC_BASE_URL`) or the app's own (such as
  `ZEPTOCLAW_PROVIDERS_OPENAI_API_BASE`). The variable then points at a door
  on the gate that forwards to the HTTPS address it held in the app's
  environment, and records the call. When it is unset, an SDK variable
  forwards to its provider's own address. Give an app's own variable the
  address the app calls when it is unset, as
  `ZEPTOCLAW_PROVIDERS_OPENAI_API_BASE=https://api.openai.com/v1` (https,
  a host name and no IP address, user, query or fragment), on a host the app
  may reach (a model key's host or an `allow:` entry); without one, it gets
  no door. Reserved names,
  model keys and boundary variables are refused. Key headers are never
  kept; redact paths, scrubbing and the span limits apply as for in-process
  capture. Formats read: OpenAI Chat
  Completions, OpenAI Responses, Anthropic Messages. Without a door, an app
  that refuses the certificate is not recorded on that host, and its first
  call there fails (a known limit; later calls pass on unrecorded). The
  result's `model_capture` names the method per host (`edge`, `model_door`,
  `none`). `enderis test` prints it in one line, and for `none` names the
  variable to add to `launch.compose.model_door`. When an app's own declared
  variable got no door, it names that variable and the `NAME=https://...`
  form instead.
- Model settings kept in the app's database (provider, base URL, key and
  model are rows the app's admin API creates, and the app reads no key from
  its environment): list each key under `model_key_placeholder` in
  `launch.compose`, such as `[OPENAI_API_KEY]`. The app's environment then
  does not get that key. The
  driver gets `ENDERIS_MODEL_KEY_PLACEHOLDER_<KEY>`, a placeholder shaped like
  the key and new for each run, and `ENDERIS_MODEL_DOOR_<VARIABLE>` for each
  model door. In `start`, write the provider, the base URL and the
  placeholder through the app's own admin route. The base URL is the model
  door's address (declare a door under `model_door` even when the app does
  not read its variable: the SDK's variable for a built-in key, or
  `NAME=https://<approved host>/<path>` for another key), or the provider's
  real https address when
  the app accepts the run's certificate. The edge puts the real key in place
  of the placeholder only in a whole key header (`Authorization: Bearer`,
  `x-api-key`, `api-key`) on a call to the key's own host: the SDK's default
  host for a built-in key, or the hosts the operator approved with
  `enderis model-keys`. A Google key is refused: its clients send the key in
  `x-goog-api-key` or the URL, where no swap happens. The real key
  never enters the app. The run needs model traces on. It stops at start
  when no door or edge answers the key's host, and stops with the fix when
  the app refuses the run's certificate there or sends the placeholder to
  another host the edge answers. A base URL whose host neither the edge nor a
  door answers cannot be detected: the provider answers 401.
- The agent's own definition rows (its prompt, tool list, model choice and
  routing, kept in the app's database): `start` may load them through the
  app's own routes or its own seed command, never by writing the database.
  The source must be pinned: a file in the repository, or one in
  `.enderis/driver/` listed in `files:`. Never write the prompt or pick the
  model yourself; when the repository has no default, the owner gives it and
  `driver.md` says so. Users, tickets, conversations and knowledge-base
  documents are world state: they come from the playground or the datastore
  seed, never from sample data. Tell the person where the definition came
  from and that it may differ from production.

Writing the files for such an app (`enderis inspect` reports it as
`compiled_app`, for Rust, Go, the JVM or .NET):

- The driver is still a Python or Node file from the template; it runs on this
  machine. `runtime: other` with `app: harness` is refused.
- No compose file: write `.enderis/compose.yaml` and list it in `files`.
  Paths in it are relative to `.enderis/`, so the build context is the
  repository:

  ```yaml
  services:
    agent:
      build: {context: .., dockerfile: .enderis/Dockerfile}
  ```

  Use the repository's own `Dockerfile` (`dockerfile: Dockerfile`) when it has
  one. Never set model keys or simulated gates in the compose file.
- No Dockerfile: write `.enderis/Dockerfile`. Compile the app when the image is
  built and start the compiled program; never `cargo run`, `go run`,
  `dotnet run` or `gradle run` at start, because each run starts a fresh
  container and would compile again. Use full image names, such as
  `docker.io/library/rust:1` or `docker.io/library/golang:1.23`, not `rust:1`.
  Never edit a repository's own Dockerfile with short names: on Podman,
  Enderis builds it again with docker.io for short names, except on a machine
  whose registries config lists registries; there the run names the image, and
  you write a Dockerfile under `.enderis/` with full names. The run names the Dockerfile
  that built the image, because it is not the customer's production build.
- A Rust Dockerfile that builds the dependencies first, with a placeholder
  `src/main.rs`, runs `touch src/main.rs` after it copies the real source and
  before the real build; otherwise cargo can keep the placeholder program.
- Declare each service the app calls in `.enderis/boundaries.md`, with its
  production `url` and, when the app reads its address from a variable, that
  variable as a `url` gate (the `enderis-onboard` skill, "2. Declare what the
  code actually does"). Each declared variable name must appear in a file of
  the repository. Declare the model key names under `model_keys:`.
- In a run the app reaches its real model, the exact hosts under `allow:`, and
  each declared REST or MCP service through its door or at its production
  host over HTTPS (a fixed host). A boundary with neither a `url` gate nor an
  HTTPS production host on port 443 is listed in `cannot_mock`, and a call to
  its host is refused and named. A client that speaks only gRPC or HTTP/2
  cannot reach a simulated service.
  The onboard result's `limits` lists what the box does not cover; report it.

### A harness

When no front door can be launched or driven, the harness calls the same function
or agent object the front door calls, with the same prompt, tools, model and
settings; name the front door it stands in for in `driver.md` and the report.
An interactive CLI can be driven: use section "An interactive CLI". Call the
app's entry function directly only when its front end cannot be driven, such
as a full-screen terminal UI (Textual, Ink, curses).
Copy `template/python-harness/` (`driver.md`, `driver.py`) or
`template/node-harness/` (`driver.md`, `driver.mjs`), the names onboarding
prints as `driver_template`, to `.enderis/driver/` with `enderis skills show`
as above, then fill in `load_agent` and `ask`. For the framework calls, print
`enderis skills show enderis-agent-driver harness-frameworks.md`.

```markdown
front_door: harness
app: harness
isolation: exclusive
runtime: python                    # or node
command: [python3, driver.py]      # node: [node, driver.mjs]
app_env: [SITE_NAME]               # non-secret settings the agent needs
```

- Enderis starts the driver in the folder you onboard, with the run's simulated
  services, switched-off services, model keys and `app_env` already in place,
  before the driver imports anything. One process serves one run, so the same
  agent object answers every wake; keep the conversation in `ctx.state`.
- The command must start `python` or `node` with the agent's dependencies:
  for example `[uv, run, python, driver.py]`. Nothing is installed at run time.
- The helper (`enderis.driver`, or `@enderis/driver` in Node) must be the
  driver's first import. It moves the protocol off stdout and stdin, so what
  the agent, a native library or a child process prints goes to the log.
- Load the agent in `start`, not at import, so `enderis driver check` works.
- The harness gets an empty `HOME` of the run's own, as a launched app does.
- `settings`, `app_env` and model keys share the one process: a name in two of
  them is refused. Never list a model key or a boundary gate.
- Claude Agent SDK: its `claude` CLI is a native program the in-process guard
  does not reach. Its model traffic goes through the run's proxy
  (`HTTPS_PROXY`), which allows only the model host and declared hosts. MCP
  servers given in `mcp_servers` are not simulated yet: switch them off under
  `off:` or keep the agent's tools in-process (SDK MCP tools, which the guard
  covers).

### An interactive CLI

When the app's front door is a CLI that asks questions (typed prompts,
arrow-key menus), the driver runs that CLI and answers it the way a user
would. Do not import the app and call its entry function: that skips the
CLI's own setup and defaults. Copy `template/terminal/` (section 2), set
`COMMAND` to the command a user runs, and write `drive`:

- `Terminal(argv, env=None, cwd=None, cols=120, rows=40)` starts the CLI on a
  terminal, in the agent's folder, with the driver's environment plus `env`.
- `term.expect(text_or_regex, timeout_s)` waits for a prompt and returns the
  screen. It raises `AgentTimeout` when the prompt does not come and
  `AgentError` when the CLI exits first.
- `term.line(text)` types an answer and presses enter. `term.send(...)` types
  named keys (`enter`, `up`, `down`, `space`, `tab`, ...) or text.
- `term.wait(timeout_s)` waits for the CLI to exit. `term.screen()` is what
  the CLI printed since the last keys (with their echo), without control
  codes. Return the part a user reads as the answer.
- Take each answer from the wake message as a user would: a ticker named in
  the message is the ticker typed. Keep the CLI's default for a prompt the
  message does not settle, and name each mapping in `driver.md`.
- The template starts one CLI per message. For a CLI that is a conversation,
  keep the `Terminal` in `ctx.state` between wakes and close it in `stop`.
- The CLI inherits the run's simulated services and guard only as a Python
  program started with plain `python` or a Python console script. A native
  program or `python -I` does not get them.
- Keep `front_door: harness` and `app: harness`.

## 3. Check, onboard, run

- `driver_launch_in_enderis`: start the repository's own server or use
  `launch.handler`. This check does not inspect `launch.compose` overrides.
- `driver_listening_socket`: make the driver call the app instead of opening a
  server; the app and a harness driver may listen.
- `driver_imports_app`: call the app's front door from a launched or
  attached app's driver; harness drivers may import it.
- `driver_reads_model_key`: do not read, set or copy a model key (a built-in
  one or one listed under `model_keys:`) where the app's process would get it
  (the run placeholder of a key under `model_key_placeholder` is not a key):
  a harness driver's code or `command`, a launched app's `launch.process`, a
  `.env` in the driver folder, or a compose override under `.enderis/`.
  Enderis gives model keys to the app only under their own names. When the
  app reads its key under another name, such as `LLM_API_KEY`, list that name
  under `model_keys:` in `.enderis/boundaries.md`, have the runner operator
  approve it with `enderis model-keys <NAME> --host <HOST>`, and onboard again.
- `model_key_copied`: a run stops when an `app_env:` or `settings:` value is
  the value of a model key. Never put a model key under `app_env:` or
  `settings:`; declare it under `model_keys:`.
- `onboarding_changed_customer_file`: undo the change. Only the repository
  owner may keep an edit they made: they run `enderis onboard --accept-changes`
  at a terminal. You never run it; ask the person to. Edits before the first
  onboard are not checked.
- `onboarding_baseline_missing` (unknown): there is no baseline, and a passing
  check never starts one. Only the repository owner onboards again to start it.

During Enderis-launched runs in the repository folder itself (no run copy),
changes to JSON, YAML, TXT and other data,
lockfiles, caches, databases, logs, build output and configuration are allowed,
except source code, shell scripts, Markdown files, manifests (including
`langgraph.json`, `Containerfile*` and `Procfile`) and nested repositories or
submodules; file-name and extension exclusions ignore case.
The check covers the onboarded package plus files directly at the repository
root. An open baseline older than 24 hours reports unknown
(`onboarding_baseline_expired`); onboard again to recheck.

An unavailable Git check reports unknown and does not fail onboarding.

```sh
enderis driver check .enderis/driver           # manifest, hash, describe; runs local code
enderis onboard <agent-path> --name <agent-name> # finds .enderis/driver/ and says so
# a launched app starts with each run
enderis run <agent-path> --list
enderis run <agent-path> --eval <name>
```

`--name` is the agent's product name (a slug); without it the agent takes the
driver's `name`. Each name is its own agent, so keep it the same on every
onboard. Any change to a listed file, including `driver.md`, needs
`enderis onboard` again. Status `ready` means the driver is registered, not that the app is up.
Onboarding is not finished until `enderis chat --check` gets a real answer from
the agent and the first evals have run (the `enderis-onboard` skill).

## 4. Read the run

Run `enderis runs get <run id>` for the verdict, each check and its reason, and
the final state; `enderis runs get <run id> --evidence` adds the trace. A
person can open the printed run link.

- **Conversation:** every reply the driver returned is a message from the
  agent, in order. A wake with no reply is silence, which can be correct.
- **Outcomes:** escalations are listed with their wake. Evaluators read them as
  `run.outcomes`.
- **Front door and app:** check they say what the driver really does.
- **Failures:** an agent failure or agent timeout is the app's side (down,
  error, slow). An Enderis error at the driver is the driver's side (crash,
  a bad result, an unanswered call other than a wake). A missed wake deadline is
  an agent failure when some run of the agent has answered a wake through this
  driver; otherwise (a new or changed driver) the run has no verdict, because the
  driver may be the stuck part. Set `timeout:` if the agent normally takes longer. `AgentTimeout` raised in
  `start` is an Enderis error too: the app never started, so the run is not
  graded. Read the stop log for output the driver held but could not deliver.

Then run a second eval right after the first and confirm nothing from the first
run appears in it.

## Rules

- Never edit customer code, config or scripts. Add files only under
  `.enderis/`. Compose or environment overrides that start the app are allowed.
- Never write a stand-in for an app that has its own server: launch its entry
  point. Never write the app's storage, fake its sign-in or install state, or
  call framework internals. Create that state through the app's own routes.
- Never put a secret in `driver.md`. Settings name variables; values come from
  the environment.
- Never acknowledge the app's output for a wake Enderis did not accept.
- Never raise `AgentError` for a message the agent cannot use; it is only for
  an app that is down or crashing.
- If an `enderis` command fails and the fix is not clear, run `enderis faq`
  before you try again.
- Never commit or push unless asked.
