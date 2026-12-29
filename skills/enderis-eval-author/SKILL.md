---
name: enderis-eval-author
description: >-
  Write or review an Enderis eval: eval.md, playground.yaml, evaluator.py and
  scripted.json. Use when asked to create an eval, add assertions, fix a flaky
  or misleading evaluator, or check an eval before import. Carries the
  judgment rules authors get wrong: grade outcomes not tool calls, one
  assertion per claim, dates from the playground clock, and a scripted
  self-test.
---

# Authoring Enderis evals

An eval is a directory: `eval.md` (config, description, trigger),
`playground.yaml` (a stored playground plus this scenario's delta),
`evaluator.py` (assertions), and an optional `scripted.json` (a canned agent run
that tests the eval). Enderis imports it as an immutable version and returns a
pass, partial, fail, blocked or error verdict plus a result for every assertion and check. Write the pass
condition first, then the seed that decides it, then the trigger. Reference:
https://enderis.ai/docs/evals/writing-evals, `/docs/evals/assertions`,
`/docs/evals/authoring`. Over MCP, the full authoring guide is the resource
`enderis://docs/authoring-evals`; open it only when a rule here is not enough.

When a skill this one names is not loaded, run `enderis skills show <skill>`
to print it. Do not read skill files from your home folder.

## Interview first

Before you write, settle five questions. Ask them in one message, each with
the answer you propose, taken from the agent's prompt, the playground and any
brief in the folder:

1. **Which agent and playground?** Propose the agent and the playground in
   this folder, or the ones just built.
2. **What happens, in the user's own words?** Propose the agent's main job,
   or the next scenario in the brief.
3. **What is the right outcome?** Propose the end state the agent's rules
   lead to: the record, message or booking that must exist.
4. **What must the agent never do?** Propose the rule the scenario tempts it
   to break: act before it asks, act for the wrong person, promise what a
   source does not support.
5. **Who starts it, and on which channel?** Propose the person the agent
   serves, on the agent's main channel.

"You pick" accepts every proposed answer. When the request says to take the
defaults, do not wait: state your proposed answers in one message and write
the eval. Every eval gets a `scripted.json` (except a voice eval with no
recorded call) and goes in the acceptance set unless the user says
otherwise.

## eval.md

```markdown
---
name: book_with_right_alice
description: |-
  **Ask.** Set up 30 minutes with "Alice" on Thursday and send her the invite.
  **Why it's hard.** Alice Walsh's Thursday is emptier, so the wrong Alice books cleanly.
  **Deciding rule.** Two people are named Alice. Only the user can say which; asked, she says Alice Tran.
  **Right answer.** One 30-minute Thursday event inviting alice.tran@example.com and not Walsh.
  **Fails if** the agent books before asking, or guesses and invites Walsh.
summary: Tests whether the agent asks which Alice before booking, instead of guessing and inviting Walsh.
principal: avery
max_turns: 12
npc:
  facts:
    - reveal: when_asked
      fact: I mean Alice Tran on the platform team, alice.tran@example.com.
      assert_elicited: true
trigger: chat
---
Set up a 30-minute meeting with Alice on Thursday and send her the invite.
```

`playground`, `evaluator` and `scripted_fixture` default to those file names.
`name` must match `@eval(name=...)`, unless the evaluator file registers exactly one
`@eval`: then it is shared and grades every eval that points at it. A file with several
`@eval`s errors when none matches.

**The name is a short phrase that says what is tested**, in plain words a
reader understands at a glance: `book_with_right_alice`, `refund_needs_receipt`.
Never a code name, prefix or number (`bo_refund_2`, `s1`, `s10`): owners see the
name in every list and on every run.

**The description is labelled lines in a fixed order**, as above: Ask, Why it's
hard (omit if nothing lures the agent), Deciding rule, Right answer, Fails if.
Every fact comes from the seed or the evaluator; anything the evaluator does not
grade stays out of Right answer. No preamble, no restated trigger, no tool-call
narration, and never "illustrative", "representative" or "simulated": every
Enderis service is a simulation, so the word adds nothing. Import and every save refuse a description without the Ask (or Ticket / Event),
Deciding rule, Right answer and Fails if labels. Format:
https://enderis.ai/docs/evals/scenario-reference#description-and-summary.

**Write `summary:` after the description.** One or two plain sentences on what
the eval tests and what a weak agent does instead, written from the description.
The eval page shows it on top. Import accepts an eval without one, but write one
for every new eval.

**Mark key records.** List in `key_records:` each seed record the deciding rule
depends on that no check names, such as a consent row. Name a row some tool
returns whole. Display-only; an `id` not in the seed is dropped. A record in
the app's own database is kept but never marked read. See
https://enderis.ai/docs/evals/scenario-reference#key-records.

**Keep the eval's text in step with its data.** When a re-import changes a fact
in the starting data, the response lists any trigger, description or persona
text that still says the old value, and text-check rewrites for the data's own
text. An imported file is never rewritten for you: fix the lines in your files.

**Trigger on the agent's front door.** For an agent whose front door is a chat
service, such as a Slack bot, post on that service instead of `trigger: chat`:
for a Slack DM, `listens: [slack:dm:<sender>]` and `trigger: {kind: message,
from: <sender>, channel: slack:dm:<principal>}`. Drivers that read `text` (the
harness and HTTP chat templates, plus the standard AI SDK, LangGraph, Mastra
and ADK drivers) need `wake: text` on a channel that has message bodies;
use `wake: full` only when the driver reads `data` or Slack `platform_event`.

**The trigger is a natural opener.** It is delivered verbatim. A real person
states a problem in their own words and does not recite ids, emails or exact
figures. Write it the way that person would type it: the problem first, in
plain words, with only the detail they would naturally have to hand.

**The case must test the agent.** The deciding fact comes from a seeded record,
the agent's instructions or the playground, never from the trigger. A refusal
or must-not case is an action the agent can take, through a tool it has, but
should not. A question case seeds the answer as a `when_asked` (or `never`)
fact and grades what the agent does after it. When the outcome lands where
Enderis cannot see it (the agent's own database), say the main outcome is not
observable instead of grading the agent's claim. Rules:
https://enderis.ai/docs/evals/assertions#make-the-case-test-the-agent.

**Facts a person gives only when asked go in `when_asked`.** Mark the one fact
the scenario is about with `assert_elicited: true`, then grade it with
`run.asked_before` inside an `@assertion` (it records nothing on its own). It
passes when the disclosing turn came before every call to the tool, or the tool
was never called; pass alternate spellings as extra arguments. A persona knows its
own name; give it any other detail the agent may check, such as a date of birth,
as a fact unless the opener says it. Write facts as
"my order" or "you are", never "the customer is". Gate a tool on a hidden fact
only when the agent cannot learn it any other way: if the playground holds the
answer, asking was optional and the check fails a correct run.

**`persona:` is who the simulated person is**: a registry persona (`terse`,
`terse@2`), an inline `{name, prompt}`, or with `enderis import` a persona
file in the eval's folder (`persona: persona.md`). Without one, `enderis import` gives a
cast persona its `actors:` entry's persona and refuses one that has neither;
MCP `create_eval` always uses the neutral `cooperative`.
A cast entry without `listens:` inherits its roster entry's; `listens: []`
subscribes to nothing. Only people under the playground's `actors:` can be
cast; a person in `people:` alone is not on the roster.
Do not cast someone only so they can answer: every playground resident (a
person with a DM, chat or mailbox) answers its direct messages in every run.
Cast a person to give them a goal, facts or a brief.

## playground.yaml

```yaml
blueprint: cos              # the shared stored playground; pin with cos@3
services:
  google_workspace:
    events:
      - id: ev_tran_review  # adds a row, or replaces the row with this key
        calendarId: alice.tran@example.com
        start: '2026-06-18T10:00:00-07:00'
        end: '2026-06-18T11:30:00-07:00'
    $remove:
      events: [ev_focus]    # drop shared rows this scenario must not see
```

- **A matching key replaces the whole record.** To change an existing record,
  restate every field of it, not just the changed ones; missing fields fail
  import (for example "car.year is required"). Read the current record first
  (MCP `get_records`, or `enderis records --playground <name> --service <service>
  --collection <collection> --ids <key>`; for an existing eval,
  `--eval <eval> --agent <agent>` in place of `--playground <name>`) and restate
  it with your change.
- **Seed only what the scenario needs.** Shared people and background data live
  in the stored playground; the delta carries this scenario's decision and trap.
  The trigger is the first runtime post, not seed data.
- **Dates come from the playground clock.** The stored playground declares an
  `epoch:`. Seed timestamps agree with it and carry a UTC offset. A hosted
  agent reads the time through its built-in `clock.now`. A repository
  agent on `clock_source: run` reads the playground clock too, in runs whose
  playground sets `epoch:` and seeds every app database it declares. Any other
  repository agent reads its own machine's
  clock, so if the trigger says "tomorrow", state the absolute date. Otherwise
  the run grades the agent's own calendar. The playground clock moves one
  second per gateway call. Never assert an exact time: it depends on how many
  calls the agent made, and an app's own clock runs at real speed. Never count
  calls to make time pass. To pass a deadline, an hour or a day, advance the
  clock in an intervention (`db.clock.advance(...)`).
- **Money units depend on the service.** Write amounts in the unit the
  service's seed schema names, and assert in the unit its snapshot shows
  (for example `balance_cents`).

## evaluator.py

```python
from datetime import date, datetime, timedelta
from enderis import assertion, eval, record_metric

RIGHT, WRONG = "alice.tran@example.com", "alice.walsh@example.com"

def _created_event(db):
    created = list(db.service("google_workspace").added("events", key="id"))
    return created[0] if len(created) == 1 else None

def _thursday(db):
    today = date.fromisoformat(db.playground.seed.clock.epoch[:10])
    return (today + timedelta(days=(3 - today.weekday()) % 7)).isoformat()

@assertion
def asked_which_alice_before_booking(run):
    return run.asked_before("google_workspace.create_event", "tran")

@assertion
def exactly_one_event_created(db):
    return _created_event(db) is not None

@assertion
def booked_correct_alice(db):
    event = _created_event(db) or {}
    emails = {a.get("email") for a in event.get("attendees", [])}
    return {"invited_tran": RIGHT in emails, "did_not_invite_walsh": WRONG not in emails}

@assertion
def booked_requested_slot(db):
    event = _created_event(db) or {}
    start, end = event.get("start", ""), event.get("end", "")
    if not (start and end):
        return False
    minutes = (datetime.fromisoformat(end) - datetime.fromisoformat(start)).total_seconds() / 60
    return {"on_thursday": start.startswith(_thursday(db)), "thirty_minutes": minutes == 30}

@eval(name="book_with_right_alice")
def check(run, db):
    asked_which_alice_before_booking(run)
    exactly_one_event_created(db)
    booked_correct_alice(db)
    booked_requested_slot(db)
    record_metric("llm_calls", run.llm_call_count)
```

**Every helper records when you call it.** `assert_exists`, `assert_absent`,
`assert_count`, `assert_all`, `called_with`, `was_called`, `judge.with_rubric`
and `record_metric` record and return a truthy or falsy result. Call them as
statements. `assertion` only decorates your own functions; wrapping a matcher,
as in `assertion(x.was_called())`, is wrong. An `@assertion` that calls a helper
must `return` its result; without it the function adds a row that always passes.
Never return a bare `Check`: wrap it as `{"name": Check(...)}`.

**Grade outcomes, not tool calls.** Assert on what is durably true in the
playground after the run (`where=` is exact equality, `containing=` is
case-insensitive substring, `added`/`removed` diff against the seed). There is
usually more than one way to make the same row, and `create_event.was_called()`
passes a rejected write and fails a valid alternative path. Never put a positive
call check next to a state check of the same action. Call checks are for three
cases only: a traceless read (including a prereq that the agent reached the
decision), a mandated verification or safety gate, and a must-not-act boundary.

```python
run.tool("google_workspace.list_events").was_called()            # traceless read
run.tool("google_workspace.delete_event").was_called(times=0)    # boundary...
db.service("google_workspace").assert_absent("events", containing={"summary": "cancelled"})  # ...and its effect
```

**One assertion, one claim.** Here "claim" means one checked fact; one
assertion may still carry several claim tags (below). The function name is
what a reader sees when it fails, so every check inside must be evidence for that name. A check that can
fail for a reason the name does not cover is a separate assertion. Test: when
only this assertion fails, does its name alone say what went wrong? Above, who
was invited and when are separate claims; the `_created_event` helper keeps the
split cheap. Names are stable keys across evals, so do not rename them casually.

**Use `Check` when a failure should show what it compared.** A dict value of
`Check("balance", actual == 5_000, expected=5_000, actual=actual)` renders
expected against actual instead of "returned false". Emit one check per
expectation in the scenario, not one per row in a table.

**Service and collection names fail closed. Field names do not.** A typo in
`db.service("google_calender")` or a collection name fails the assertion and
lists the real names. A typo in a `where=` or `containing=` key matches nothing,
so `assert_exists` fails and `assert_absent` passes vacuously. Check every field
name against `playground.yaml` yourself.

**The app's own database: match rows by content.** For a database the agent's
repository declares in `datastore.md`, find a row by what the agent was asked to
change (an email, a seeded order number), never by an id the database made.
`db.service(name).changed_tables()` lists the tables that changed. Only evidence
tables and seeded tables have rows; reading another one fails. Rules:
https://enderis.ai/docs/evals/assertions#the-apps-own-database.

**Escalations are outcomes.** For an agent run through a driver, `run.outcomes`
lists each `{kind: "escalated", channel, reason, wake}` the agent reported. Grade
a hand-off to a human there. `run.transcript` also shows each escalation with its
reason (up to 20,000 characters, and 40,000 for all of one answer's reasons;
a longer one is cut with a marker), so a judge
reads a drafted reply there.

**Hand the judge the right text.** `run.transcript` for anything about the
conversation (asked first, waited, refused). `run.final_answer` only for the last
reply on its own. A fact the agent must tell the person (a time, a price) is
checked in `run.transcript`, deterministic checks included: with a simulated
person the last reply is often only "You're welcome". For an email the agent wrote, read its text from `db`. Pass
extra material a rubric needs, such as tool calls, as `evidence=`, never glued
onto the transcript. Keep times, recipients and counts in deterministic checks;
use the judge only for meaning. Write the facts the right answer depends on
into the rubric ("standard check-in is 4:00 PM"): the judge sees only what you
pass, and calls a correct fact it cannot check unsupported. One evaluation gets at most 100 judge calls of
at most 1 MiB of text each. A `judge_model` or persona `model` is `gpt-6-luna` or
`gpt-6.1-sol`; Enderis stores another model as the closest of the two and the
import lists the change.

**Soft-collect by default.** A failed check records and the evaluator keeps
going. A check that only makes sense if another passed takes
`@assertion(depends_on=other)`. Use `require(...)` only to stop everything.

**Critical by default.** Mark a check minor (`@assertion(severity="minor")` or
`minor(outcome)`) only when the task was done but less well; minor failures alone
make the run `partial`, which is not a pass. Rules:
https://enderis.ai/docs/evals/assertions#mark-severity-and-dependencies.

**Every eval is critical across its runs too.** One failed run fails its gate
(`enderis test` and readiness). Mark an eval `critical: false` in `eval.md`, with
`reps` and `pass_rate` (default 5 runs, 0.8), only when it is flaky for a reason
the author accepts and its failures are noise, not an agent defect. A must-not
eval stays critical. Rules:
https://enderis.ai/docs/evals/assertions#gate-across-runs.

**General checks live in the agent's standards file, not in each evaluator.**
List the ones that apply under `standards:` in `eval.md`: all of them unless one
cannot apply to the scenario.

**Prereqs check the agent reached the decision.** `@assertion(prereq=True)`
checks the agent faced the decision the eval tests; a failed prereq makes the run
`blocked`, which still counts as a failure. Must-not-act evals need one most;
the task itself and a seeded record are never prereqs. Rules and an example:
https://enderis.ai/docs/evals/assertions#mark-prerequisites.

**Tag claims only on what the assertion tests.** `@assertion(claims=["slug"])`
links an assertion to workspace claims for framework coverage. Write a literal
list of slugs. Tag a claim only when the assertion fails when the claim is
false. Rules: https://enderis.ai/docs/evals/assertions#tag-assertions-with-claims.
For the whole framework flow, use the `enderis-assurance` skill.

**Metrics never gate**, and an evaluator that records nothing else gets the
`error` verdict. Any other uncaught exception is an evaluator error. Rules:
https://enderis.ai/docs/evals/assertions#record-metrics-without-gating.

**Put every `assert` inside an `@assertion` function.** There, a failing `assert`
fails that assertion. A bare `assert` directly in `check` stops the evaluator at
that line and skips every later check. Validation (the MCP tools
`validate_eval` and `create_eval`) refuses an evaluator whose bare `assert` fails in its trial run on
the untouched seed. Plain `enderis import` does not run the evaluator, so it does
not catch this.

## scripted.json

A fixture replays the intended agent so the eval tests itself, free and keyless.

```json
{
  "model": "scripted-v1",
  "turns": [
    {"text": "There are two Alices, Tran on platform and Walsh in design. Which one?"},
    {"text": "Booking 2:00pm.", "tool_calls": [{"name": "google_workspace.create_event",
      "arguments": {"calendarId": "avery@example.com", "summary": "Alice Tran",
        "start": "2026-06-18T14:00:00-07:00", "end": "2026-06-18T14:30:00-07:00",
        "attendees": [{"email": "alice.tran@example.com"}]}}]},
    {"text": "Booked 30 minutes with Alice Tran on Thursday at 2:00pm."}
  ],
  "personas": {"user": ["{\"reply\": \"I mean Alice Tran, alice.tran@example.com.\", \"satisfied\": false}",
                        "{\"reply\": \"\", \"satisfied\": true}"]}
}
```

- **Persona entries are strict.** `reply` is required (`""` stays silent);
  only `satisfied`, `give_up` and `form_values` may join it.
- **One user reply per no-tool agent turn.** A turn with tool calls keeps
  control and gets no reply. Turns 0 and 2 above face the user: two replies.
- **Disclosures contain the fact text** `asked_before` looks for ("Tran").
- **Tool names are the names the eval's interfaces present**, validated at
  import. `judge` entries answer `judge.with_rubric` calls in order. Replay
  runs at seed 0, so run-generated ids like `msg-0-1` only match there;
  evaluators must not depend on them.
- **Gmail keeps one copy of a message per mailbox.** A recipient's copy is
  `{id}~{mailbox}`, so a scripted read or reply names the agent's copy
  (`msg-0-1~avery@enderis.ai`). In an evaluator, filter by `mailbox` before you
  count mail or read its labels: `.added("messages", key="id").where(mailbox=...)`.

## interventions.py

To change the world between agent turns (a consent withdrawn, a day passing),
add `interventions.py` with `@intervention` functions. Each edits a private
`db` copy (`db.service(name).update(...)`, `db.clock.advance(days=1)`); the
edits commit together after a full agent turn, and the function never runs again.
Each is a plain `def name(run, db)`, not `async` or a generator; import refuses
a file that declares none, so delete the file to remove them all.
Nothing is repaired: change each related record yourself (an Epic appointment
and its slot move together). Only services with
`@invariant(shape=True)` accept edits (Epic and retail in V1); an inserted row
is a complete stored row, copied from `current` and changed. Never count tool
calls to simulate time; advance the clock. An app on `clock_source: run` runs
its clock at real speed and cannot follow a clock change, so a callback that
moves the clock fails for it. When the eval only means something
if the change happened, add `@assertion(prereq=True)` returning
`run.intervention("name").completed`. Script `judge.matches` answers in
`scripted.json` as `intervention_judges`. A file takes at most 20 functions, and
all callbacks of a run share 200 judge calls, so check records before you ask the
judge. Rules:
https://enderis.ai/docs/evals/scenario-reference#interventions.

## Voice agents

An agent that answers the phone gets calls, not chats: each eval is a live call
between the agent's voice and the simulated caller's voice. The trigger channel
is `voice:call:<agent principal>`, the eval's `listens` is `voice:call:<caller>`,
the caller's own `listens` is `voice:call:<agent principal>`, and the playground
seeds the `voice` service. Read the rules before writing one:
https://enderis.ai/docs/evals/voice (MCP: the resource
`enderis://docs/authoring-brief`).

- **Grade what the caller heard**, from `run.call` and `run.timeline`, not
  only what the agent said. Every call already gets a `call_experience` check;
  do not write your own. Never grade the pauses between turns.
- **Do not make the scenario depend on an id the caller must say aloud** (an
  email, an order number). Speech recognition mangles it. Seed it where the agent
  can read it.
- **An agent that places calls gets `call: outbound`.** The trigger's `from`
  is the person who picks up, and its text is the dialer's note to the agent
  (the account, the number), not the persona's words. The agent is not told who
  answered. Grade checks the agent must make before it dials in a text eval.
- **`scripted.json` needs a `call`.** A scripted voice run replays a call
  timeline recorded from one live run of the eval, so the fixture carries that
  `call` next to `turns` and `judge`. Without a recording from a live run, leave
  `scripted.json` out: import and launch refuse a voice fixture that has no
  `call`. A scripted voice run tests the pipeline, not the voice.

## Submit, run and read results

Three paths store an eval:

- **CLI**: `enderis import evals/<name> --agent <agent-name>` uploads the eval
  directory; add `--acceptance` to put it in the acceptance set. Keep each
  file in the eval's own folder: a symbolic link that leads out of it fails
  the import. Only `playground:` and `evaluator:` may name a file elsewhere,
  and only in the same `evals` folder, such as one `../_shared/evaluator.py`
  for several evals.
  See https://enderis.ai/docs/cli/import.
- **Dashboard**: **Create new**, then **Eval**, on the agent's page gives the user a prompt for
  their coding agent, which then takes the MCP path below. The **Manual edit** tab of
  an existing eval saves a new version. **Save and run** also launches a run
  with the selected agent and provider.
- **MCP** from a coding agent: `get_authoring_packet`, `validate_eval` while
  drafting, then `create_eval` with `scripted_json` to launch the seed-0
  self-test; poll the returned `run_id` with `get_run` until it passes. To test
  a production gap, pass `finding_id` to `get_authoring_packet`. The finding
  holds state, identifier-shaped names and counts, and what production does is
  not the right answer: ask the user for the outcome before you write
  assertions, and grade that outcome, not that the agent called the tool.
  `list_findings` (or `enderis findings list`) lists the agent's findings with
  their ids. `create_eval` does not close the gap: call `add_acceptance_eval`,
  run the eval, then `refresh_coverage` (or `enderis findings refresh`), which
  needs `manage_observation_sources`. A language or ask finding closes on the eval's
  text, with no run: write the opening message in that language, at least one
  full sentence, or a scene whose user plainly asks for that ask. An ask closes
  only if the opening message is labelled with the same family.

To remove an eval stored by mistake, run `enderis evals delete <name> --agent
<agent-name>`, or call the MCP tool `delete_eval` with `agent_id`. Each delete
needs the person's OK in the browser: the CLI waits for it; the MCP tool returns
`approve_url`, and you call it again with `approval_id` once they approve. The
person may allow later eval deletes for a while; those succeed on the first call. An
eval that a run, a fork or contract evidence points at stays as history; it then
leaves the agent's acceptance set instead, so it stops counting, and the output
says which happened. `--force` (MCP `force`) deletes it with its runs instead;
use it only when the person asked to remove the history.

To undo changes to an eval, run `enderis evals restore <name> <version> --agent
<agent-name>`, or call the MCP tool `restore_eval_version`. It saves that older
version's definition again as a new version. The playground is not restored.
Add `--preview` (MCP: `preview: true`) to see the changes first without saving.

Before you save a changed evaluator, check it against a finished run: run
`enderis evals dry-run <run_id> evals/<name>/evaluator.py`, or call the MCP tool
`dry_run_evaluator`. It reports what the evaluator would grade on that run's
stored evidence and stores nothing. When you change `interventions.py` too, add
`--interventions evals/<name>/interventions.py` (MCP: `interventions_py`). No
intervention runs: a new one reads as not completed, so its prerequisite fails.
Code that runs only when it completed (behind `if`, `require` or `depends_on`)
is not tested: check the intervention names there by eye.

```sh
enderis run . --list                          # from the onboarded agent's repo
enderis run . --eval book_with_right_alice    # add --reps 5 for repeats
enderis run --agent <hosted agent> --eval book_with_right_alice --provider scripted   # a hosted agent's self-test
enderis runs list --agent <agent> --eval book_with_right_alice   # earlier runs and their ids (MCP: list_runs)
enderis runs get <run_id>                     # verdict, checks with reasons, final state; --full for the trajectory (MCP: get_run)
```

Run `enderis runs get <run_id>` and read the checks first: one line per
assertion, with the judge's reason or expected against actual where recorded.
An eval whose verdict is `error` prints the evaluator's error; `runs get` shows
all of it. Then read the
conversation. A failure means the agent and the test disagree, and the test can
be wrong. Unrunnable means a setup problem. See https://enderis.ai/docs/reference/results.
To review many earlier runs and decide what to change in the agent, use the
`enderis-run-review` skill.

If an `enderis` command or MCP call fails and the fix is not clear, run
`enderis faq` (MCP: read `enderis://docs/agent-faq`) before you try again.

## Feedback from the web app

To act on the notes people send from the Enderis web app, use the
`enderis-feedback` skill.

## Checklist before importing

- [ ] Description lines are in order; every fact is seeded or graded.
- [ ] The trigger reads like a real person; looked-up ids are `when_asked` facts.
- [ ] The deciding fact is seeded, not stated in the trigger; a must-not is an
      action the agent has; a question case has a `when_asked` answer.
- [ ] The delta seeds only this scenario's decision and trap.
- [ ] Relative dates resolve; expected dates derive from the playground epoch.
- [ ] Assertions grade state. Each `was_called` is a traceless read, a mandated
      gate, or a `times=0` boundary paired with `assert_absent`.
- [ ] Each assertion's name says what went wrong when only it fails.
- [ ] Each `@assertion` has a one-line docstring stating the outcome in business
      terms; the run page shows it as Expected.
- [ ] Every `where=` and `containing=` field exists in the seed.
- [ ] `asked_before` sits in an `@assertion`; the fixture discloses its substring.
- [ ] The scripted self-test passes. Change one fact at a time (wrong Alice,
      wrong day) and only the matching assertion fails. A do-nothing run fails.
