---
name: enderis-onboard
description: >-
  Connect an agent repository to Enderis: read capabilities and onboarding
  diagnostics, declare boundaries, check the real agent, build a playground,
  open its chat, then run one live eval. Use when asked to onboard, register,
  set up or verify a repository agent, chat with it, or unblock onboarding.
---

# Onboard a repository agent

Get the person to a browser chat with their own agent, then run one live eval.
Use the CLI throughout; do not set up MCP or restart the session.

Onboarding is done only when the health check (step 4) got a real answer from
the agent, and the first evals are imported and one has a verdict (step 6).
Until then, `enderis onboard`, `chat` and `run` start with a line that says
onboarding is not finished, what is missing and `Next: <command>`. When you
see that line, continue from its `Next`, even in a new session.

## Rules throughout

- Enderis does not test coding agents: agents whose job is to write code,
  open pull requests or manage a repository. If the repository's agent is one,
  tell the person that Enderis does not support this kind of agent, and stop.
- Take the defaults below without asking. Tell the person which you took.
- When a skill named here is not loaded, run `enderis skills show <skill>` to
  print it. Do not read skill files from your home folder.
- Customer code is read-only. Write only under `.enderis/`; never change the
  agent's code, config, scripts or prompts, including through launch patches.
  Never write a launcher under `.enderis/` (`driver_launch_in_enderis`).
- Never copy one model key into another key name: not in a driver, a launch
  command or an override file (`driver_reads_model_key`). Never put a model key
  under `app_env:` or `settings:` (`model_key_copied`). When the agent reads
  its key under another name, such as `LLM_API_KEY`, declare it under
  `model_keys:` and have the person approve it with `enderis model-keys`.
- When a run reports the agent changed since its baseline, undo your own edit.
  Never delete the baseline file and never run `enderis onboard
  --accept-changes`: only the person may keep a change, by running that command
  at a terminal. Ask them to.
- Find the agent's main job and how production reaches it. Use that front
  door over a test route, demo or sub-agent. Use a harness when no front door
  can be launched or driven, as `enderis-agent-driver` describes.
- Run the repository agent with production settings in the launch environment.
  Never use its demo, test, offline, mock or sample mode, a hosted copy, or a
  new agent made from its prompt. Let its real clients reach Enderis adapters.
- The app's own datastore is not an outside service. When the app keeps its
  records in Postgres, declare it as step 2's "The app's own database" says, so
  each run starts from seeded rows. Otherwise use its local database or its own
  local fallback store as it normally runs locally. That is not demo mode; the
  rule above forbids replacing its model, tools or outside services with fakes.
- When the agent's own definition (its prompt, tool list, model choice) is
  rows in the app's database, a driver may load them through the app's own
  routes or seed command from a pinned file, never from sample data or by
  writing storage. World state (users, tickets, documents) comes from the
  playground or the datastore seed. When the repository has no default, ask
  the person; never write the prompt or pick the model yourself. Say where the
  definition came from and that it may differ from production.
  `enderis-agent-driver` has the details, and how a driver gives such an app
  its model key.
- A person approves each sign-in in the browser. Never approve it for them.
- When Enderis cannot do something this work needs, report the gap as
  "Report a gap to Enderis" below says, then go on past it if you can.
- Before your final reply, finished or stuck, list each workaround you made and
  each thing you could not check: a driver, a hand-built service, a config
  override, an eval check you dropped, a run that could not start. Report each
  one that exists because Enderis cannot do something, unless you already did.
  A missing secret or a step the person must take is not a gap.
- After a failure, run `enderis faq` and read the matching entry before retrying.
  Change what caused the failure; never repeat a failing command unchanged.
- Never print secret values or write them into the repository. Never probe a
  production source without explicit consent. Never commit or push unless asked.

## 1. Read the evidence and sign in

From the repository, run:

```sh
enderis capabilities
enderis inspect . --json
enderis auth status
```

Read the prompt and production entry point; compare them with inspection's
targets, `agent`, boundaries and unresolved clients. Choose the package with
the main agent's prompt. A framework name alone does not prove support.
Each `home_config` evidence item is a path the app uses in the person's home
folder, often its config (such as `~/.name/config.json`). A run starts with an
empty home folder, so the run does not get it: tell the person which of these
the runs do not get.

Keep the context if connected to the requested workspace. Otherwise run the
person's exact sign-in command, or use:

```sh
enderis auth login --workspace <org>/<workspace>
```

**Before your next command, write the `Sign in at <link> with the code <code>...`
line it printed to the person, as it is** (including the clipboard note when present).
Give the full link and the code together; the code alone is not enough.
Never give the code without the link. Do not keep it for a later reply:
they cannot see your shell, the page may not have opened, and the code expires
in ten minutes. Run the login in the foreground; it opens the sign-in page in
the person's browser, prints that line and exits at once. If the login names a workspace id, as the person's
copied command does, they can also type the code into the box on the Agents
page they copied the prompt from. Never guess the org or workspace; omit
`--workspace` if none was named and let the person choose. Then start the
`--wait` command it printed, in the background:

```sh
mkdir -p .enderis
enderis auth login <the flags on that line> --wait > .enderis/login.log 2>&1 &
```

Continue reading code while it waits. Poll the log within the turn until
connected; if it says expired, denied or `Nothing was saved` (another org or
workspace was approved), sign in again from the start and give the new
`Sign in at ...` line at once. Leave approval to the person.
If `enderis` is not on PATH, try `~/.local/bin/enderis`.
Contexts and credentials are user-local; repository files cannot select them.

Then run from the selected package:

```sh
enderis onboard . --json
```

Read `execution_status`, `boundaries`, `model_keys`, `prompt_urls`, `agent`,
`driver_written`, `unresolved_clients`, `declaration_errors`, `cannot_mock`,
`corrections`, `switched_off` and `next_actions`. Show selected model key names once.
Shell values win over the existing package `.env`; onboarding uploads names only.

## 2. Declare what the code actually does

Write YAML frontmatter in `.enderis/boundaries.md` in the package. Keep only
claims you checked in source. Full syntax: [boundaries reference](https://enderis.ai/docs/agents/boundaries).

- Choose an inspected package with `target: <id>`; `--target` overrides it.
  It cannot select an undiscovered package: use a driver in that package.
- Use `not_boundaries: [<id>]` only for an observed guess the code never calls.
  An inferred or unreached boundary alone is no reason to remove it.
- Read each client's construction and startup conditions. Declare missing gate
  variables under its boundary id as `secret`, `flag`, `url` or `file`.
- A base-URL `url` gate is needed only for a required read with no default.
  Keep the full SDK base path in the declared `url`; leave optional overrides unset.
- Search for outside REST, GraphQL, SDK and MCP clients inspection missed.
  Declare each real boundary; for a server map, the map key is the boundary id.
  Do not redeclare a correctly inferred SDK boundary.
- Use boundary `hosts` only for passthrough; for simulated HTTP boundaries,
  list the client's extra bootstrap and auth origins as a space-separated
  string in the interface's `upstream.auth_origins` and serve their routes there.
  Onboarding records them; onboard again after changing them, or runs refuse.
  A model provider's API is never simulated: its boundary stays live. These are
  Anthropic, OpenAI (also `*.api.openai.com`), Gemini, Vertex AI, Azure OpenAI
  and Azure AI (`*.openai.azure.com`, `*.cognitiveservices.azure.com`,
  `*.services.ai.azure.com`), Amazon Bedrock runtime, Mistral, Groq, xAI,
  DeepSeek, Cohere, Together AI, Fireworks AI, OpenRouter, the Vercel AI Gateway
  and the Cloudflare AI Gateway.
  After the first run, read `blocked_egress` warnings for missing hosts of declared boundaries.
  For a client that needs a bootstrap cookie, return it with `http_response(..., cookies=[...])` and give it the production `Domain` (such as `Domain=.example.com`), so the client sends it to the other origins too; list `Cookie` in `http_headers` to read it back as the `cookie` argument. Only the cookies a simulated interface set earlier in the run reach an interface that lists `Cookie`; any other cookie the agent holds is removed. A kept `Cookie` is recorded in the run like any other argument.
- A `declare:` block replaces a wrong inferred transport or target under the
  same id. For known MCP clients, cite the constructor as `constructed_at: path:line`
  and its literal `server` or `url`; follow declaration errors to correct it.
- For unknown URL clients, use `declare: {transport: streamable_http, url: <url>}`
  for MCP, or `transport: http` for REST, without `constructed_at`.
- For an app with `runtime: other`, declare every service this way. When the
  app reads the service's address from a variable, add it as a `url` gate (for
  example `CRM_URL: url`). Enderis reads no source in that language: each gate
  name must appear in some file of the repository (build output, vendored
  code, docs and files Git ignores do not count). In a run the `url` gate names
  the service's door, which forwards the app's requests to the simulation. A
  service whose declared `url` is HTTPS on port 443 is also answered at that
  host in the run (a fixed host), so it needs no `url` gate. A boundary with
  neither shows in `cannot_mock`, and a call to its host is refused. Report
  that to the person.
- Fallback URLs need HTTP(S), no credentials, query or fragment. Stdio and SSE
  still need a known constructor/hook.
- Boundaries on one origin are told apart only by a REST `url`'s path (an MCP
  server has none). Two MCP servers on one origin, a pathless REST `url` next
  to an MCP server, or two REST `url`s with the same path fail check `origin`;
  give each REST boundary there its own base path (such as
  `https://www.googleapis.com/drive/v3/`).
- REST declarations use `transport: http` and `url`; add `interface:` when the
  origin does not select one. Follow `no_mock` to build the missing interface.
  Never put a token in the url path (such as Telegram's `/bot<token>/`).
- `model_keys: [<NAME>]` restricts which set keys pass; absent passes all set
  built-in keys, and `[]` passes none. A declaration cannot approve an extra key.
- For an extra key, have the operator run `enderis model-keys <NAME> --host <HOST>`
  and approve its terminal prompt themselves for every declared model host.
- Keep undeclared egress denied. Extra model, install or telemetry hosts go under
  `allow:`, each with the matching `why: model`, `install` or `telemetry`.
- Use `off:` only when the app runs without the service and no adapter can be built
  (a confirmed registry gap, or an information source with no live read).
- Each `off:` entry names the boundary id, `hosts`, `gates` and `why`; remove its
  `declare:` block. Report the service and what the evals can no longer test.
- Declare synthetic shapes under `credential_files`; see [credential files](https://enderis.ai/docs/agents/boundaries#credential-files).
  Never create a real key fixture or change the customer's credential file.
- Normal HTTP-agent settings go in `.enderis/launch.md` as `settings: [<ENV_NAME>]`;
  driver settings go in `driver.md`. Export values or use the existing `.env`.
  Never list model keys, boundary gates, port or reserved variables as settings.
- If the HTTP app already reads the current time from a variable, add `clock: <NAME>`
  there (for example `clock: AGENT_NOW`). Each run sets it to the playground time,
  ISO 8601 with an offset, so "today" matches the eval. Never add one to the code.
- Leave `clock_source:` out (the real clock) until the run clock proof in step 6.
- Standing checks for every run go in `.enderis/standards.py` (at most 256 KiB);
  an eval's `standards:` list picks which apply. Onboard again after a change.

Raw sockets and clients bypassing hooks and proxies may reach production; report this limit.
`unobserved_connections` reports only observations; `browser: true` marks an agent's own web browser, which Enderis neither simulates nor blocks, even under deny (allowed for reading only). Never claim containment or change customer code.

For `needs_ingress`, `needs_worker` or `no_agent_target` when an app exists, use
`enderis-agent-driver` to write, check and onboard `.enderis/driver/`; return
before running evals. When `enderis inspect` reports `compiled_app` (Rust, Go,
the JVM, .NET or another language that is not Node or Python), the status is
`ready` but no target is selected: do not run `enderis onboard` yet. The next
step is that skill's "An app in another language" (a driver with
`runtime: other` and `launch.compose`); onboard after the driver exists. Use `agent.reach`, `agent.launch` and `agent.routes` only for the real front door.
If no agent exists, use `enderis-starter-agent` and say which default you took.

Keep and test `driver_written` before editing if it reaches the main job;
replace it if it reaches a test route or sub-agent instead of the production front door.
Driver, signing, handler and Compose details belong to `enderis-agent-driver`.
That skill also covers throwaway request-auth keys the app checks; do not ask
the owner for production JWT verification keys, JWKS or bearer tokens.

Example frontmatter; replace names and source locations with facts from the app:

```yaml
---
boundaries:
  <id>: {NAME: secret}
  calendar:
    declare: {transport: stdio, constructed_at: src/mcp.py:40, server: "@cocal/google-calendar-mcp"}
  tools:
    declare: {transport: streamable_http, url: https://tools.example.com/mcp}
not_boundaries: [headers]
off:
  - {name: search, hosts: [search.example.com], gates: [SEARCH_TOKEN], why: No adapter or live read}
allow:
  - {host: models.example.com, why: model}
---
```
Run `enderis onboard . --json` again until `declaration_errors` is empty.

### The app's own database

Find where the app keeps its records: its database URL variable, its compose
database service, its migration command. When that is Postgres, write
`.enderis/datastores/<name>/datastore.md` (full syntax: [the app's own database](https://enderis.ai/docs/agents/launch-settings#the-apps-own-database)):

- `name` (lower-case letters, digits and `_`, starting with a letter; the
  folder's name) unique in the workspace and not the name of a simulated
  service (`crm`, `slack`), `engine: postgres`, and the `image` the app
  uses (its own image when it needs extensions).
- `env`: each variable the app reads for its address, as a template such as
  `DATABASE_URL: "{url}"`. The schema command (or, with none, the app the
  template build starts) and every run give the app these variables. For a
  compose app, `service:` names the database service; the database keeps
  its service name, and the front door's service gets the variables filled
  with that service's address.
- `schema.command`: the app's own migration command, run from the package
  folder; `schema.inputs`: the migration files. It gets the app's model keys,
  so never put a key or a placeholder for one in `datastore.md` or a compose file.

Then run `enderis datastore build <name>` and
`enderis import .enderis/datastores/<name>`, and onboard again. When the app
reads its database address from a config file, not the environment, a run
cannot point it at its own database: do not declare it, and report the gap:

```sh
enderis report --kind simulation --key datastore:config_file --summary "<what the app reads>"
```

Never change the app's config to make it fit. A store that is not Postgres
runs as it normally runs locally, and the evals cannot seed it. Report that gap:

```sh
enderis report --kind simulation --key datastore:not_postgres --summary "<the store's engine>"
```

## 3. Connect boundaries and check onboarding again

```sh
enderis connections list --json
```

- A built-in adapter for the same product: assign it with
  `enderis connections set <boundary> --adapter <adapter name>`.
  Do not use `--suggested`; its name ranking is not evidence.
- A row with an `offer` says what Enderis gained since that fits it, or that
  nothing simulates it (`report_gap`). Follow `offer.next`. Ask the person
  before a switch away from the real service, a live read, an own host or
  their own simulation; the runs before the switch are the baseline.
- No clear match for a service needing simulation: use `enderis-adapter-author`.
  Prefer an interface over a built-in service that models the API; otherwise build both.
  Every system of record gets a simulation, even with placeholder credentials.
- An information source whose state the eval does not need and whose key is
  available may use `enderis connections set <boundary> --passthrough --read-only`
  when supported. Tell the person it reaches the real service and needs a
  read-only key or role. Never seed that live-read product in the playground.
  Ask whether stored runs should keep its personal data, then add
  `--remove-personal-data` or `--keep-personal-data` (the default) to the same
  command; the same applies to plain passthrough and an external host. When
  the person names the reply fields that hold personal data, add
  `--personal 'GET /path/*:field,other'` (one per operation) to the same
  command, or run it alone later to keep the routing.
  Declare a REST live read without `interface:`; it needs no adapter.
- With no key, or when in doubt (including a keyless source), build an adapter
  with `enderis-adapter-author`; never stop to ask for live access.
- If reads use other methods or unannotated tools, declare `reads:` under that
  boundary and report it. Never declare `POST /graphql` as a read.
- Plain passthrough needs the person's explicit request. An external host with
  writes needs their named non-production host and permission for writes;
  use `enderis connections set <boundary> --external <url> --allow-writes`.
  Add only owner-approved origins to `.enderis/credential-hosts`; report the host
  and permission. Routed connections otherwise drop customer credentials.

After declaration or launch changes, onboard again. Read diagnostics by `code`;
follow their `next` or `next_actions` description before running the command.

- `confirm_boundary` is a guess: correct the declaration or build the adapter.
- `sdk_interface` can be checked live only when `execution_status` is `ready`.
- `no_boundaries` needs a source review; use `--no-boundaries` only if it calls none.

Do not attempt a chat while execution is blocked. If the real app cannot run,
report the blocker, command/output, file and line, which side must fix it, and
what is done. Do not draft evals for it. A missing adapter is work to do first.
Repository errors belong to the owner; a mismatched local runtime belongs to
this machine; an unsupported route or API defect belongs to Enderis: report it
as "Report a gap to Enderis" says.

## 4. Build a first playground and run the health check

Use `enderis-playground-author` and its guide, which
`enderis skills show enderis-playground-author playground-authoring.md`
prints. For this first playground, skip the interview and audit; take these
defaults:

- Sources: the real system prompt, its tools and the person's agent description.
- Services: every simulated connection's service, plus the driver's channel service.
  Seed the underlying built-in service when an interface uses one. Read schemas
  with `enderis tools schemas <service> --json` before writing rows.
- Size: the agent, the person chatting, two to four others, 5–15 records per service.
  Label the blueprint's description as simulated data.
- Path and name: `.enderis/playgrounds/<agent name>-first/blueprint.yaml`,
  with `name: <agent name>-first`.

```sh
enderis import .enderis/playgrounds/<agent name>-first
enderis chat --check --json --playground <agent name>-first
```

For a service front door, add the same `--channel` and `--as` to the check and
chat; seed the conversation and its participants. They take any channel an eval
trigger can use, also a channel of your own service. For example, a Slack DM uses
`--channel slack:dm:<agent person> --as <person>` and an IM with both Slack ids.
A Slack Events API driver hears only mentions, DMs and assistant threads: use
`--channel slack:mention:<agent person> --as <person>` with a person in a room
with the agent. A GitHub PR or issue bot uses
`--channel github:thread:<issue_id> --as <person>` (or
`--channel github:mention:<agent person> --as <person>` for `@handle` mentions),
with a seeded PR/issue and participants who have `handles.github` in `people`
and matching rows in `services.github.users`.

Read every check's `code`, `detail`, `next` and any `correction`. Fix failed
checks and repeat until `ok: true`. `ok: null` means unknown; follow its `next`.
Never explain a failed check away: a check that did not get a real answer is
not passed. One exception: when `front_door` got a real answer and every check
still failing is an `unserved_request` for a route the simulation lacks, add
each route when the `enderis-adapter-author` skill lets you, and report the
rest as a gap. Then do not stop: go on to step 5 and step 6, write three to
five evals for what works, import them and run one live. The CLI then asks for
the evals, not the check. Name each gap and its report id in the final report.
When the agent cannot answer the check's plain greeting (a bot that
takes commands, such as `/review owner/repo#12`), set `sample_message` in
`driver.md` (the `enderis-agent-driver` skill), onboard again and repeat.
When only the person can fix a check (a missing model key), tell them what to
do and stop; the CLI records where onboarding stopped.
Every code: [diagnostic codes](https://enderis.ai/docs/cli/reference#diagnostic-codes).
A `next` for the repository owner is theirs: tell the person, never do it yourself.
Do not drop a boundary because this greeting did not use it. After changes to
`.enderis/`, connections or the playground, onboard again when metadata changed, then repeat the check.
Read live run findings the same way. Fix drivers or declarations, never the agent.

## 5. Start the chat and give the link

For a driver that declares `settings`, pass them to each chat and run: `NAME=… enderis chat …`, never in `.env`.
Start chat in the background before authoring evals:

```sh
enderis chat --playground <agent name>-first < /dev/null > .enderis/chat.log 2>&1 &
```

Wait for the `chat: ` link in the log. Open it once with the available browser and
give it to the person. If opening fails, print it and continue. Keep the chat process running.
The chat is not the end of onboarding: go on to step 6.

## 6. Evals, one live run, report

While the person chats, deepen the playground with history, ordinary noise and
the records the evals need; import it again. The open chat keeps its own version.
Use `enderis-eval-author` to draft three to five evals under `.enderis/evals/`:
the main job, a hard prompt case, and a case that needs refusal or a question.
In each, the deciding fact comes from a seeded record, the agent's instructions
or the playground, never from the trigger. The refusal case must be an action
the agent can take, through a tool it has.
Use the real service channel for a service front door.
Under `interfaces:`, list each adapter as `- {service: <service>, interface: <adapter name>}`;
otherwise the eval uses `<service>-canonical`. A scripted fixture is optional here;
it cannot replay the repository agent's own model calls.

```sh
enderis import .enderis/evals --agent <agent name> --acceptance --authored-by coding-agent
enderis run . --eval <main job eval>
```

Fix import errors. Run only this one eval live; further runs wait for the person.
Read the run with `enderis runs get <run id>`: verdict, each check and its
reason, final state. A run with a verdict (pass, partial or fail) ends
onboarding; one with no verdict does not. If `enderis run` prints `waiting: … is in use by another command`,
the open chat holds the app or folder: leave the run waiting in the background,
or run it after the chat ends, and say which. If the eval is at fault, fix it,
import it and run once more. Never weaken it to pass.

### The run clock proof

When an eval's playground sets `epoch:`, prove the run clock
([the run clock](https://enderis.ai/docs/agents/launch-settings#run-the-app-on-the-playgrounds-date)):

1. Add `clock_source: run` to `.enderis/launch.md` (an HTTP agent) or `driver.md`,
   and run `enderis onboard . --json` again. `clock_source_unsupported` means
   Enderis cannot load the clock into this app: remove the line.
2. Run the first eval whose playground sets `epoch:` (the first that seeds a
   datastore, when there is one) with `enderis run . --eval <name>`. It makes
   real model calls under the shifted clock.
3. Keep `run` when the run completes. When a real outbound call fails (an expired
   signature, a certificate not yet valid), or the run is blocked because the app
   did not take the run clock, remove the line, onboard again and note the host
   or the app's output.

Never change the agent's code yourself. The one change Enderis may ask for is the
clock override, and only about time: when injection is not possible and the app
can take the override (onboarding prints `Clock: real` with the override
contract) or injection failed the proof, and only
when the agent has an eval that seeds a datastore or the person wants time-related
grading. Show the person the contract the onboarding output prints and let them
decide; it is never a blocker. Once their app has it, set `clock_source: override`
and run step 2 again. An app in a box (`runtime: other`) has no run clock yet.

Report: chat link; defaults taken; each Enderis gap you went past and its report id; connection choices and adapters built;
home-folder paths the runs do not get (`home_config`);
switched-off services, reasons and lost coverage; eval names; live run link and verdict;
the clock state and its reason (`run` by injection, `run` by override, `real`
because the app cannot take it, or `real` because the proof failed, with the host).
For failure, name whether the eval, agent, machine or Enderis is at fault, with run evidence.
Name any remaining blocker and what is already complete. Never report
onboarding as done while the CLI still says onboarding is not finished.

To run the acceptance set in the person's CI (a pull request job and a main-branch
job, with a GitHub Actions example), follow
https://enderis.ai/docs/run-a-repository#run-it-in-ci. Set it up only when asked.

Tell the person once that they can mark replies, checks and evals as good or
wrong in the web app, then ask you to work on their feedback. When they ask,
run `enderis feedback` once and act on every open note as the
`enderis-feedback` skill says, closing each note.

## Report a gap to Enderis

A gap is something Enderis cannot yet do that this work needed: a client
inspection does not recognize, a library no route adapter patches, a front door
the runner cannot launch, model calls capture misses, an operation a built-in
service does not model, or a skill rule that reads two ways. A bug in the
customer's agent is not a gap. Designed behavior is not a gap either, such as
an unresolved client the customer declares, a REST client inspection does not
list (inspection does not look for them; declare the boundary), or
`needs_ingress` with no app server, which a driver handles. But when you write
a driver because inspection missed an app server the repository has, such as
a FastAPI or Express route it did not take for the front door, that miss is a
gap: report it once with kind `inspection` and the server's package as the key.

Run `enderis report` once for each gap (MCP: `report_gap`), then go on past
the gap if you can. When a `next_actions` entry prints an `enderis report`
command, run it as printed. Otherwise choose the key by kind, so one gap
always gets one key:

- `route` and `inspection`: the package name as published, such as
  `curl_cffi` or `@modelcontextprotocol/sdk`.
- `adapter`: the built-in service's name (not its interface's) and the
  operation, such as `google_workspace:users.drafts.send`. A service Enderis
  does not have at all is `missing_service:` and its package, or its host when
  it has no package; onboarding and `connections list` print that command.
- `launch` and `capture`: the diagnostic code.
- `skill`: the skill name.

```sh
enderis report --kind route --key curl_cffi --summary "<what happened>" --details "<what you tried and expected>" --repro-file <file>
```

The repro file is the smallest script that shows the gap. It holds no
customer code, names, hostnames or secrets. Follow what the command prints:
`enderis update` when the fix is out, the workaround when there is one.
`enderis report list` shows the workspace's reports and each gap's state.
A `gap_fixed` entry in onboarding's `next_actions` means a gap this workspace
reported is fixed or has a workaround: undo the workaround it needed, such as
a driver or a passthrough, and onboard again.
