# Definitions

A definition is a JSON document (or a YAML document the host decodes and
passes to `LoadMap`). `Load(data, kinds)` checks its shape, resolves step
kinds against the host's, compiles every expression, checks the graph, and
**type-checks every expression and parameter block**. It reports every
problem at once, each with its step name, and returns a definition only when
there are none.

```yaml
name: string                 # optional
description: string          # optional
schemas:                     # optional; named types for input and output
  triage: {type: object, required: [kind], properties: {kind: {enum: [bug_fix, feature, other]}}}
input:                       # optional; an object schema for the run's input, read as `input`
  type: object
  required: [repo]
  properties:
    repo: {type: string, description: "..."}
    depth: {type: integer, default: 2}
steps: [...]                 # the first step is the start step
on_failure: [...]            # optional; runs once, in order, when the run fails
finally: [...]               # optional; runs once, in order, once the outcome is decided
outputs:                     # optional; templates over step values
  verdict: '${{ review?.verdict }}'
canvas: {groups, notes}      # optional; a visual editor's groups and notes (Canvas)
```

Without `outputs`, a run's outputs are keyed by the steps where a path
ended normally: each holds that step's latest visit, so a later pass of a
loop wins.

**Glossary.** A **definition** is the loaded document, and a **run** is one
execution of it with one input. A **step** is an entry in `steps`,
`on_failure` or `finally`. A **path** is a line of execution: a run starts
on `main`, a fork starts child paths, and a join merges them. A **visit** is
a step entered on a path; loops make more visits, shown as `@2`. A **unit**
is one piece of work in a visit: the step itself, or one `each` item, shown
as `[3]`. An **attempt** is one try at a unit, shown as `#1`; a retry is a
new attempt at the same unit. A postgres **job** is the outbox row for an
attempt or a timer, and a **claim** is one worker's lease on a job.

**Step IDs.** A `StepID` names an attempt and is unique within its run:

```text
<path>/<step>[@<visit>][[<index>]]#<attempt>

main/review#1            main.tests/lint@2[0]#3   (second visit, item 0, third attempt)
failure/page#1           finally/release#1        (an on_failure and a finally step)
```

A path's ID records how it forked: `main.tests` is the branch of `main` to
`tests`. When a path forks again, as a loop does on every pass, the new
branch gets a suffix: `main.tests~2`. The suffix only counts, so a loop that
runs for months keeps IDs of the same length. Treat path IDs as labels;
only the whole StepID and its unit are keys.

`StepID.Unit()` drops the attempt (`main/review#2` is unit `main/review`),
so every attempt at a unit shares it; `Step()` and `Attempt()` read the
other parts. Hosts key jobs and results on the run ID with the StepID, and
side effects outside the host (a payment provider's idempotency key) on the
run ID with the unit, so a retry does not repeat them ([hosts](hosts.md)).

## Steps

| Key | Meaning |
| --- | --- |
| `name` | Required in `steps`. Optional in `on_failure` and `finally`, where an unnamed step is named by its position (`on_failure_1`, `finally_1`, ...). An identifier, unique across all three lists, and not a [reserved name](#reserved-names). Expressions read the step's value by this name. |
| `description` | Optional text for people and tools (`Step.Description`). Not passed in `Command.Config`. |
| *kind key* | Exactly one: a host kind (`agent: reviewer`, `action: github.create_review`) or `join`, `set`, `expr`, `sleep`, `wait`. |
| `output` | The schema of the step's output: inline, a basic type (`output: string`), or a name under `schemas:`. Host kinds and `wait` only. |
| `with` | Parameters, evaluated at dispatch. Host kinds only. |
| `each` | An expression producing a list. One dispatch per item, in parallel. Host kinds only. |
| `concurrency` | With `each`: how many items may be in flight. Default: all. |
| `continue_on_error` | With `each`: failed items become `{error: {type, message}}` instead of failing the step. Read item fields with `?.` (`it?.error`). |
| `next` | Where to go: a step name, a list of names and `{step, when}`, or a `switch`. |
| `match` | For a list: `all` (default) follows every matching edge, `first` only the first. |
| `retry` | `{max_attempts, backoff, max_backoff, factor, errors}`, or a number for `max_attempts`. Host kinds and `wait` only. |
| `catch` | `[{errors, next}]`, or a step name: route a terminal failure instead of failing the run. Host kinds and `wait` only. |
| `timeout` | A duration such as `5m`, counted from when the attempt may start (dispatch, or its retry backoff), so time spent waiting for a worker counts. The attempt fails with type `timeout` (retryable). A timeout that fires while the run is paused is re-armed at Resume instead ([hosts](hosts.md#cancel-pause-and-abort)). Host kinds only, and required on `wait`. |
| `max_visits` | How many times a path may enter the step. Bounds loops; one entry more fails the run with type `max_visits`. |
| `approval` | `{errors, timeout}`: hold an attempt that fails with one of `errors` for a person to approve ([Approving a blocked job](#approving-a-blocked-job)). Host kinds only, not with `each`. |
| `layout` | `{x, y, edges}`: where a visual editor draws the step ([Layout](#layout)). Any step, in any list. The engine ignores it. |

For a host kind, the kind key and every key not listed above (`model`,
`instructions`, ...) go into `Command.Config` unevaluated, and
`Kinds.ValidateConfig` checks them; on a control kind such a key is an
error. The output schema travels with the dispatch as
`Command.OutputSchema`, so a host can ask a model for exactly that shape.

### Layout

`layout` keeps a visual editor's drawing in the definition, so positions
an editor saves survive a load and a save. `x` and `y` place the step's
node; `edges` holds bend points for the step's outgoing edges, keyed by
the target's name, in order from the step to the target:

```yaml
- name: review
  agent: reviewer
  next: [{step: merge, when: "review.ok"}, {step: revise, when: "!review.ok"}]
  catch: escalate
  layout:
    x: 320
    y: 80
    edges:
      revise: [{x: 320, y: 200}, {x: 120, y: 200}]
```

`x` and `y` are required numbers, in whatever units the editor uses. An
`edges` key must be a `next`, switch or `catch` target of the step; edges
from one step to the same target share one list. Any other key is an
error. Load exposes it as `Step.Layout` and never passes it in
`Command.Config`. It changes nothing about a run, though, like
`description`, it is part of the document and so of its hash: a moved
step is a new definition version, and runs already started keep theirs.
Boxes around steps and free notes live in the top-level
[`canvas`](#canvas).

### Control kinds

- `join: [a, b, c]` waits for the paths that can still reach it, merges
  them and continues. The names are steps that must have settled on an
  arriving path, not what it waits for ([Joins](#joins)). `join: []` names
  nothing.
- `set: <value>` writes down a value without the host: a literal, map or
  list whose strings may hold templates (`set: {to: primary, alert:
  '${{ input.alert }}'}`). Its type is inferred.
- `expr: <expression>` computes one value without the host: a bare
  expression, like `when`, whose result is the step's value. Its type is
  inferred.

  ```yaml
  - name: failing
    expr: fetch.tests.filter(t => t.status == "fail").map(t => t.name)
  ```

  Use `expr` to compute a value and `set` to write one down. A string
  that should be the step's value goes in `set` (`set: primary`):
  `expr: primary` fails to load, and the error suggests `set`. A line break
  is white space in an expression, so a YAML `|` or `>-` block may split a
  chain anywhere (`fetch.tests` on one line, `.filter(...)` on the next). A
  plain YAML value that starts with `!`, `{`, `[`, `"`, `*` or `&` is not
  read as text, so quote it: `expr: '!approve.ok'`.
- `sleep: 1h` waits by asking the host for a timer.
- `wait: true` waits for a delivery: the outside world sends the step's
  result, and the run goes on with it ([Waiting for a
  delivery](#waiting-for-a-delivery)).

### Waiting for a delivery

`sleep` waits for a time; `wait` waits for a delivery. A wait step has no
handler. It stays in flight until someone delivers its result with
`Deliver`, or until its `timeout` fails it with type `timeout`:

```yaml
- name: build
  action: build
  next:
    - approve
    - notify

- name: notify
  action: ask_release_manager

- name: approve
  wait: true
  timeout: 72h
  output:
    type: object
    required:
      - ok
    properties:
      ok:
        type: boolean
  catch:
    - errors:
        - timeout
      next: expired
  next:
    switch: approve.ok
    cases:
      true: deploy
    default: rejected
```

- The delivered value is the step's value, checked against its `output`
  schema and typed by it, so `approve.ok` is a boolean. A `StepFailed`
  delivery fails the step.
- The caller names the step: an event's `StepID` may be `approve`. The host
  resolves the name to the waiting attempt and stores the full StepID
  ([hosts](hosts.md#delivering-a-result)). A second delivery after the step
  completed is a duplicate and changes nothing (outside a loop; see below).
  Once the run has ended, a durable host returns no error for a repeat
  outside a loop, and `ErrNotWaiting` inside one; the local host returns
  `local.ErrNotRunning` in both cases. A delivery before the run reaches
  the step, or after it timed out or failed, fails with `ErrNotWaiting`:
  the answer was not taken.
- Start the wait and the step that asks for the answer from the same step,
  as `build` does above. Both start together, so the wait is in place
  before anyone is asked.
- `timeout` is required. For no deadline, give a long one, such as `8760h`.
- `retry` waits again with a new attempt. The new attempt waits from the
  moment the old one fails: a delivery during the backoff settles it, and
  the backoff only delays the start of its timeout.
- A wait takes `output`, `timeout`, `retry`, `catch`, `next`, `match` and
  `max_visits`. It takes no `with` (no handler reads it) and no `each`.
- A wait does not bound a loop the way `sleep` does, since deliveries can
  come fast: a loop through a wait needs `max_visits`.
- In a loop, between two visits of the wait, a delivery by name fails
  with `ErrNotWaiting`, even when the last visit completed: it may be an
  early answer for the next visit, and dropping it would lose it. To
  repeat an answer for a visit in a loop, deliver to its full StepID.

## Routing

Two forms, for two jobs.

**`switch` routes on one value.** Most branching is "a step classified
something; go one of three ways":

```yaml
- name: classify
  agent: triage
  output: triage                    # kind: bug_fix | feature | other
  next:
    switch: classify.kind
    cases:
      bug_fix: fix
      feature: [build, announce]    # several targets fork the path
    default: other                  # or [] to end the path
```

Validation checks the cases against the value's type: a case the value can
never take is an error (`bugfix`), and so is a switch that does not handle
every value of an enum (or both booleans) without a `default`. A value with no
fixed set of values, or of unknown type, needs a `default`. Keys are compared
with a string value directly, and with the JSON encoding of a number or
boolean (`"true"`, `"3"`, `"1000000"`, never `"1e+06"`).

**`when` is for conditions.** An edge with `when` is followed when the
expression is true. It must be a boolean, statically and at run time:
`when: verify` (a list) is an error; write `len(verify) > 0`. An edge
without `when` always matches. Under `match: all`, the default, every
matching edge is followed, and more than one forks the path. Under
`match: first` only the first is, so a list of `when` edges is an if /
else-if / else chain:

```yaml
- name: gate
  action: ci.check
  match: first
  next: [{step: fix, when: 'gate.failed > 0'}, ship]    # ship is the else
```

Without `match: first`, `ship` would be followed every time. So under the
default match, Load rejects an edge without `when` listed after a
conditional one, because it reads as an else. Set `match: first` for if /
else, or `match: all` to follow both. Unconditional edges listed before the
conditional ones are accepted.

### Decisions

A **decision** is a question the run asks a decision model when it leaves a
step, to choose the next step. Write it in a `when` or a `switch`, with one
of two functions:

- `decide(question, subject)` asks a yes-or-no question about the subject
  and returns the probability of yes, a number from 0 to 1. Compare it with
  a threshold.
- `choose(question, subject, options)` asks which option fits the subject
  and returns one of them. Its type is the enum of the options, so a
  `switch` on it must handle each one, or have a `default`.

```yaml
- name: intake
  action: refunds.fetch
  match: first
  next:
    - step: approve
      when: decide("Is this refund legitimate?", intake.body) > 0.9
    - step: deny
      when: decide("Is this refund legitimate?", intake.body) < 0.2
    - step: human_review

- name: route
  action: tickets.fetch
  next:
    switch: choose("Which team owns this?", route.body, ["billing", "engineering", "other"])
    cases:
      billing: billing_queue
      engineering: eng_queue
      other: triage
```

The host answers, not the definition: it registers the `decision` kind and
a handler for it ([hosts.md](hosts.md#decisions)). Without that kind, Load
rejects `decide` and `choose`. The rules:

- The question is a string literal, and the options a list of at least
  two distinct, non-empty string literals. The subject is any expression. A string goes to the
  model as it is; any other value goes as JSON with sorted keys, so to
  give the model several inputs, write a map literal:
  `decide("Ready to merge?", {"diff": draft.diff, "failures": tests.failures})`.
- Decisions are allowed only in `when` and `switch`, not inside `map`,
  `filter` or another list function, and not in a subject.
- Every decision in a next block is asked before routing, so guards in
  the condition do not protect its subject. Load types each subject
  alone and rejects a read of a possibly-null value:
  `x != null && decide("q", x.body) > 0.5` fails when `x` may be null.
  Write `x?.body`, or pass the whole value. Other run-time failures
  pass Load and fail the run: `len(x) > 0 && decide("q", x[0]) > 0.5`
  fails on an empty `x`.
- When the step settles, the run asks every decision in its `next` block
  in one job, then routes on the answers. **Every call is asked**, whatever
  the rest of the expression does: `match: first`, `&&`, `||`, `if` and
  `try` skip none. The same question about the same subject is asked once,
  so the two edges above cost one ask. A cheap check that should avoid an
  ask belongs on an earlier step.
- The run saves each answer with its question. A replay, or a reloaded
  run, routes on the saved answers and never asks again. Each visit of the
  step asks again; a decision is not a visit and does not count toward
  `max_visits`.
- A decision gets 3 attempts; any failure uses one; after the third, the
  step fails. Each attempt has 1 minute, with the usual backoff between
  them. It never uses the step's `retry` or `timeout`: those are for the
  step's own work. An answer of the wrong kind is a failure with
  `invalid_output`, and uses an attempt like any other.
- A decision that still fails is a failure of the step it leaves: the
  step's value becomes `{error: {type, message}}`, and its `catch`
  applies, else the run fails. A control step cannot have `catch`, so
  there the run fails.
- The answers are not data: later steps cannot read them. To keep an
  answer, ask it in a step.

## Expressions

`each`, `when`, `switch` and `expr` are bare
[Risor](https://github.com/deepnoodle-ai/risor) v3 expressions. In `with`,
`set` and `outputs`, a string without `${{ ... }}` is a literal, a string
that is exactly one `${{ ... }}` keeps the expression's type (a list stays a
list), and anything else renders as text, including a template with spaces
around it (`' ${{ 1 + 2 }} '` is the string `" 3 "`). These are Risor's
templates, in its two modes (value and string). The one exception is a
single trailing newline, which a YAML `|` block adds: `"${{ x }}\n"` is the
value of `x`, with its type, and a string value does not keep the newline.
`\r\n` or two newlines (a `|+` block followed by a blank line) still make
text:

```yaml
with:
  state: pending                                               # the string "pending"
  findings: '${{ correctness.items }}'                         # a list
  title: 'Review of #${{ input.event.pull_request.number }}'   # a string
  run: 'echo ${HOME}'                                          # text: only ${{ }} is a template
  note: 'write $${{ x }} for a literal'                        # $${{ escapes the opener
```

Rendered text writes null as the empty string, and a list or map as compact
JSON.

Globals:

| Name | Where | Value |
| --- | --- | --- |
| `input` | everywhere | the run's input, with defaults applied |
| *step name* | everywhere | its output once it settled on this path, else null; an `each` step's is the list of item outputs in item order; a caught failure's is `{error: {type, message}}` |
| `item`, `index` | `with` of an `each` step | the element and its position |
| `error` | `on_failure` | `{step, step_id, type, message}` |
| `run` | `finally` | `{status, error}`: `status` is `"completed"`, `"failed"` or `"cancelled"`; `error` is `{step, step_id, type, message}` when the run failed, else null |

Field names may be any word, reserved ones included: `error.type`,
`input.event.sender.type`.

**Values that may be null** ([Types](#types) says which) are read with
`a?.b`, which is null when `a` is null instead of failing, or given a
fallback with `a ?? b`, which is `b` when `a` is null. **A field that may
be missing** takes a fallback the same way: `a.b ?? "none"` is `"none"`
when `a` has no key `b`, as when `b` is null. Only the read just before
`??` is forgiven: `a.b.c ?? "none"` still fails when `a` has no `b`, and a
field that no schema allows is still an error. `try { expr } catch
{ fallback }` gives `fallback` when `expr` fails at run time (an index out
of range, a failed conversion). The type checker's "may be null" error
is answered by `?.` or `??`, and its "may be absent" error by `??`.

`??` does not mix with `||`, `&&` or comparisons without parentheses:
write `(a ?? 0) > 1`. `if` and `try` are whole expressions: in an operand,
put them in parentheses. A conditional value inside an expression is
`c ? a : b`.

### Functions

Risor's library: `len`, `string`, `int`, `float`, `bool`, `type`, `fail`,
`abs`, `floor`, `ceil`, `round`, `min`, `max`, `range`, `fixed` and `walk`, and
methods on strings (`s.toUpperCase()`, `s.split(",")`, `s.startsWith("x")`,
...), lists (`xs.filter(x => x.ok)`, `xs.map(x => x.id)`,
`xs.some(x => x.ok)`, `xs.every(...)`, `xs.find(...)`, `xs.count(...)`,
`xs.sum()`, `xs.sortBy(x => x.n)`, `xs.first()`, ...) and maps (`m.keys()`,
`m.values()`, `m.entries()`). A lambda names its parameter:
`tests.filter(t => t?.error != null)`. Besides the library:

| Function | Result |
| --- | --- |
| `concat(a, b, ...)` | the lists joined; null arguments are skipped |
| `decide(question, subject)`, `choose(question, subject, options)` | a [decision](#decisions)'s answer; `when` and `switch` only |

Keep expressions as glue: references and a little shaping. Logic that is
complex, consults the outside world, or deserves a record in the run's history
belongs in a step.

### Reserved names

Expressions read a step by its name, so a step's name must be a name an
expression can read and must not hide anything an expression uses. Load
rejects a step named after:

| Group | Names |
| --- | --- |
| The globals Apply binds | `input`, `item`, `index`, `error`, `run` |
| Risor's reserved words | `true`, `false`, `null`, `const`, `if`, `else`, `in`, `not`, `try`, `catch`, `match`, `as`, `is`, `nil`, `let`, `var`, `for`, `while`, `do`, `break`, `continue`, `return`, `function`, `throw`, `finally`, `import` |
| Names of functions | Risor's library: `abs`, `bool`, `ceil`, `fail`, `fixed`, `float`, `floor`, `int`, `len`, `max`, `min`, `range`, `round`, `string`, `type`, `walk`; the engine's: `concat`, `decide`, `choose` |

A step named like a function would hide it in every expression. Load's
message says which group the name is in. The library's names are the ones
Risor's environment lists, so a later Risor version may add to them.

Only step names are checked. A property of the input, a field of an
output, an output's name and a schema's name may be any string: an
expression reads a field after `.`, where any word, reserved or not, may
stand (`input.match`, `a.type`).

Moving from expr: `const`, `else`, `in`, `not`, `catch`, `match`, `as`,
`is`, `let`, `var`, `for`, `while`, `do`, `break`, `continue`, `return`,
`function`, `throw`, `finally`, `import`, `null`, `fail`, `fixed`, `range`,
`type` and `walk` are newly rejected. `it` and expr's own functions (`split`,
`upper`, `filter`, `map`, `count`, `coalesce`, ...) are no longer reserved.

## Paths and joins

A run starts with one path, `main`. When more than one edge matches, the path
forks: it goes on to one target, and each other target starts a child path
named after it (`main.correctness`). So that a loop stays on one path pass
after pass, it goes on to the branch that comes back: the target the path left
the fork along last time, if the path is back and that target matched; else
the first target whose branch a join on the way back to the fork names, else
the first from which the fork can be reached again, else the first target. A
child starts as a copy of its parent, so which branch stays on the parent
changes only the IDs. A join merges the arriving paths and continues on one of
them: the path the others forked from, if it arrived, so after a fork and a
join the run is back on `main`; otherwise the arrival with the lowest ID (two
joins each take part of a fork, and the forking path went to the other one).
Either way the choice depends only on which paths arrived. A path that matches
no edge ends. The run completes when every path has ended.

### Joins

A join is synchronization plus an assertion. It **waits** for every live
path that can still reach it (in the current pass of the loops it is in;
see below), then merges the paths that arrived and continues. It **checks**
that each step it names has settled on some arriving path. The names are
not what it waits for: they are steps the join guarantees have run, so the
steps after it can read them without `?.`. A branch the join does not name
still holds it:

```yaml
- {name: checkout, action: ci.checkout, next: [lint, tests, docs]}
- {name: lint, action: ci.lint, next: j}
- {name: tests, action: ci.test, next: j}
- {name: docs, action: ci.docs, next: j}
- {name: j, join: [lint, tests], next: report}   # also waits for docs
- {name: report, action: ci.report}
```

Load rejects a name that a path can skip on its way to the join, so the
join could fire without it: a step on a `when` edge, on one switch case of
several, past a branch whose conditional edges may all fail (the branch
then ends), or one a `catch` route bypasses (`join: X may not have settled
when the join fires ...`). Read an optional
branch with `?.` instead of naming it:

```yaml
- {name: checkout, action: ci.checkout, next: [tests, {step: bench, when: input.bench}]}
- {name: tests, action: ci.test, next: j}
- {name: bench, action: ci.bench, next: j}
- {name: j, join: [tests], next: report}         # naming bench here fails Load
- {name: report, action: ci.report, with: {bench: '${{ bench?.summary }}'}}
```

Like the type checker, the check treats each condition as possibly true
or false on its own, so it can reject a join whose conditions always agree
(`when: x` on one edge and `when: '!x'` on the other). It does not follow
a loop's back edges, so it cannot see what a later pass skips; for a join in
a loop, the run-time check is the backstop, and the run fails with type
`join`.

### Joins and loops

A **loop** is a set of steps that can all reach each other. Its **head** is
the step paths enter it at. A **pass** of a loop starts each time a path
enters its head; a path counts its own passes, and the passes of its
ancestors before it forked. Loops nest: a loop inside a loop body has its own
head and passes. Which steps form a loop, and where its head is, follow from
the graph alone, never from the order steps or edges are listed in.

A join fires once per pass of the loops it is in. A join in no loop fires
once.

- **Who it waits for.** A join waits for every live path that can still
  arrive in the pass it is firing for. A path in that pass holds it if it can
  reach the join without going back to the head of a loop the join is in. A
  path in an earlier pass holds it if it could still catch up. Paths
  going around a loop the join is **not** in hold it, so a join after a poll
  loop waits for the loop to finish:

  ```yaml
  - {name: s, action: x, next: [poll, other]}
  - name: poll
    action: x
    max_visits: 10
    match: first
    next: [{step: wait, when: '!poll.done'}, {step: j}]
  - {name: wait, sleep: 30s, next: poll}
  - {name: other, action: x, next: j}
  - {name: j, join: [], next: fin}      # waits for poll to finish; fin runs once
  - {name: fin, action: x}
  ```

- **What it checks.** A step the join names must have settled, on a path
  that arrived, in the current pass of every loop the step shares with the
  join. In a loop `h -> [a, b] -> j: join [a, b] -> h`, the second pass
  of `j` needs `a` and `b` from the second pass. A named step before the
  loop counts in every pass, and a join after a loop sees what settled in
  any of the loop's passes.

- **Branches that go around on their own.** A fork branch may go back to
  the loop head without reaching the join. Its next pass arrives in the
  join's next firing, not this one.

Because a path only ever goes from "can still arrive" to "cannot", each
firing has the same arrivals in every order of successful completions, and
the firings of one join happen in pass order.

Two shapes are rejected at `Load` because their passes would be ambiguous:
a join inside a loop that can be entered at more than one step (route the
other entries through one head), and a join naming a step it follows only
through the head of a loop they share (the step never settles in the
join's pass).

### Order

Apply is deterministic: the same events in the same order give the same
states and commands. Beyond that, successful completions of steps in flight
at the same time may arrive in any order and the run reaches the same final
state and dispatches the same steps, which the property tests check. That
does not hold for failures and timeouts: a failure that arrives before a
sibling's success fails the run before the success can dispatch anything
after it, and a timeout races its step's result.

## Failure and finally

A step fails when its attempt fails and no retry applies, when its `with` or
`each` expression fails, when its params or output do not match their schemas,
or when its output is too large. An `each` step fails as soon as one item
fails (after its retries), unless `continue_on_error`: the items still in
flight are cancelled, the rest are never dispatched, and their late results
are ignored. The step's error is that item's. A matching `catch` routes the
path instead.
Otherwise the run fails: everything in flight is cancelled, and the
`on_failure` steps run in order with `error` bound. If one of them fails, the
run fails with both errors (`RunError.OnFailure`) and the rest do not run.

`on_failure` is failure handling, like a `catch` for the whole run: it
reads `error`, and a failure in it is part of the run's failure. A
cancelled run does not run `on_failure`. A cancel that arrives while
`on_failure` steps run cancels them, and the run is cancelled.

`finally` steps are cleanup, like a `finally` block: they run once the
run's outcome is decided, whatever it is, in order, and each runs even if
an earlier one failed.

```yaml
finally:
  - name: release
    action: locks.release
    with: {lock: '${{ lock?.id }}'}
  - name: notify
    action: slack.post
    with:
      text: '${{ run.status }}: ${{ run.error?.message ?? "ok" }}'
      cleanup: '${{ release?.error == null }}'
```

**When they run.** When every path has ended (after `outputs` are
evaluated), when the run has failed (after `on_failure`), or when it is
cancelled (after the steps in flight are cancelled). They take the same
step shapes as `on_failure` steps: host kinds, `set` and `expr`, with `with`,
`output`, `retry` and `timeout`; not `next`, `catch`, `each`, `join`,
`sleep` or `wait`.

**What they read.** `run` is the outcome: `run.status` is `"completed"`,
`"failed"` or `"cancelled"`, and `run.error` is the run's error when it
failed and null otherwise (read it with `?.`). Every step of `steps` and
`on_failure` may not have run, so reading one needs `?.` or `??`. An
earlier finally step has settled, but if it failed its value is `{error:
{type, message}}`, as after a catch, so read it with `?.` too
(`release?.error`, `release?.id`). `finally` steps cannot read `error`
(use `run.error`), later finally steps, or the run's outputs, which they
can compute from the same steps. Nothing outside `finally` can read a
finally step. Since they read only the outcome and settled values, the
same outcome and values give the same cleanup.

**Failures.** A failing finally step does not change the outcome: a
completed run stays completed. Its failure is recorded in
`State.FinallyErrors` and on the terminal command (`Command.FinallyErrors`,
each a `RunError` with the step, StepID, type and message), so hosts can
alert on cleanup that did not finish, and the next finally step runs.

**The run's status.** While finally steps run, the run is `completing`,
`failing` or `cancelling`, after its outcome (`failing` also covers
`on_failure`). `RunStatus.Outcome()` maps these to `completed`, `failed`
or `cancelled`. The terminal command (`RunCompleted`, `RunFailed` or
`RunCancelled`) comes when the last finally step is done, so a host learns
that the run finished only after its cleanup.

**Cancelling.** A cancel decides the outcome once. Delivering it again, as
a durable host may, changes nothing, and the finally steps it started run
to the end. A cancel that arrives while finally steps run, after the run
completed or failed, is a no-op too. To stop cleanup, send the cancel with
`Force: true`: the finally step in flight gets `CancelStep`, the rest never
run, and the run finishes with the outcome it already had (a run that
completed still completes, with its outputs). A forced cancel of a running
run skips its finally steps. Each finally step that did not run to the end
is in `FinallyErrors` with type `cancelled`.

A host that cannot advance a run ends it with `Abort`, which runs neither
`on_failure` nor `finally`; the postgres host does this after `MaxClaims`
([hosts](hosts.md)).

### Approving a blocked job

`approval` lets a person approve a job that something blocked, such as a
guard that flagged it, instead of failing the step:

```yaml
- name: deploy
  action: deploy
  with:
    target: ${{ plan.target }}
  approval:
    errors: [guard_blocked]
    timeout: 24h
  catch:
    - errors: [guard_blocked]
      next: report
```

An attempt that fails with a type in `errors`, retryable or not, is held:
it does not retry and the step does not fail yet. The engine dispatches an
approval job in its place, of the built-in kind `approval`, with the held
job's params, which it keeps. The host's approval handler asks a person,
and the answer is the job's output: `{"approved": true|false, "reason":
"..."}`.

- **Yes** runs the same job again with the params the person saw, approved
  (`Job.Approved`): a guard runs it without a check. The approved job gets
  the step's whole `retry` budget, and the visit is never held again.
- **No**, or no answer within `timeout`, fails the step with the type of
  the error that blocked it, not retryable, so the same `catch` routes it.
  The message adds `rejected: <reason>` or `not approved within 24h`.
- **A broken approval job** (its handler failed, its claims ran out, or
  its answer is not `{approved, reason}`) fails the step with type
  `approval_failed`, not retryable: no person was asked.

`errors` and `timeout` are required. `approval` is for host steps: not
`wait`, `set`, `sleep` or `join` steps, not `each` steps, and not
`on_failure` or `finally` steps. Load fails a definition with `approval`
when the host has not registered the `approval` kind
([hosts](hosts.md#approval-jobs)). A definition cannot approve a job
itself: only an approval job's answer sets `Job.Approved`.

## Input and outputs

### Input

A run is started with one input, a JSON object, read in expressions as
`input`. The definition's `input:` is its schema: inline or the name of a
schema under `schemas:`, and it must describe an object (`type: object`).
Apply validates the input against it at Start: required fields come from
`required`, and a property's `default` fills it in when it is absent or nil,
so `input.depth` above is never nil. Load checks every default against its
property's schema. Without `input:`, the input is an untyped object.

The engine does not know what caused a run; that is the host's business.
A host that starts runs from events puts the event into the input, for
example the provider's payload under `event` and what the host knows about
the event under `meta`:

```yaml
schemas:
  pull_request_event:
    type: object
    required: [repository, pull_request]
    properties:
      repository: {type: object, required: [full_name], properties: {full_name: {type: string}}}
      pull_request: {type: object, required: [number], properties: {number: {type: integer}}}
input:
  type: object
  required: [event]
  properties:
    event: pull_request_event
    meta: {type: object, properties: {type: {type: string}, source: {type: string}}}
steps:
  - name: review
    agent: reviewer
    with: {pr: '${{ input.event.pull_request.number }}'}
```

A scheduled or manual run may have no input at all.

### Outputs

`outputs` maps a name to a template, evaluated once every path has ended
(see [Types](#types) for which steps it can rely on). An entry may also
take the long form, which adds a schema and a description; the two forms
mix:

```yaml
outputs:
  verdict: '${{ review.verdict }}'            # short form
  summary:
    value: '${{ review.body }}'
    schema: {type: string}                    # inline, a basic type, or a name under schemas:
    description: The review's summary, for callers of this workflow as a tool.
```

An object with a `value` or `schema` key is the long form, and then only
`value`, `schema` and `description` are allowed. Any other object is a
short-form template object (`counts: {ok: '${{ len(a) }}'}`); to output a
literal object with a `value` key, use the long form: `{value: {value: 1}}`.

`Load` checks the type of each `value` against its `schema` the way it
checks `with:` against a kind's params schema, and checks the schema's
defaults. A value that may be nil needs a nullable schema
(`{type: [string, "null"]}`) or a `??`. When the run completes,
Apply validates each value against its schema. A mismatch Load could not
prove (a number where the schema wants an `integer`, a value from an
untyped step) fails the run with type `invalid_output` and no `Step`,
listing every mismatch, and `on_failure` runs as for any failure. A
declared property that is absent is filled with nil, as in step outputs.

**A workflow as a tool.** A host that lets an agent or another workflow
call a workflow needs its contract. `Definition.Outputs` holds each
output's `Value`, `Schema` and `Description`, and
`Definition.OutputSchema()` returns them as one JSON Schema object (a
property per output, all required, no others), ready for a tool
definition's output schema. Outputs without a schema are unchecked (`{}`).
A definition with no `outputs:` has no output contract (`OutputSchema()`
is nil).

**A workflow written for a step.** A host that runs a definition it did
not write, such as one an agent wrote for a step to run, passes
`workflow.RequireOutputs(schema)` to `Load` with the schema the step
needs, usually the step's `Command.OutputSchema`. Then `Load` checks the
outputs against it: an output with a schema is typed by its schema, and
one without by its value. A required output that is missing, a type that
does not fit, or an output the schema does not allow is a problem like any
other, marked `(required by the caller)`, and the author can fix it before
the run starts. A definition without `outputs:` fails to load: its
outputs would be whichever steps its paths end at. What types cannot decide is left to the step's own output
validation (`invalid_output`). See
[Generated workflows](hosts.md#generated-workflows).

## Types

Every expression is type-checked when the definition is loaded, against:

- `input`, typed by the `input:` schema. A field that is not required and
  has no default may be null, and reading a field that is not declared is an
  error. A definition with no `input:` accepts any object, so there `input`
  is an object whose fields are unchecked: `input.foo` validates and fails
  at run time if `foo` was not passed. Declare `input:` to have reads of it
  checked.
- each step's value: its `output` schema (or the host's, see
  [hosts](hosts.md)), the list of item outputs for an `each`, the inferred
  type of a `set` or `expr` (inferred before anything is checked, so a step
  that reads one around a loop sees its type), null for `join` and
  `sleep`. A `wait` is typed by its `output` schema, like a host step. A
  step with no schema is unchecked.
- `item` and `index` in an `each` step's `with`, `error` in `on_failure`,
  `run` in `finally`.

The checker reports misspelled fields (`classify.knd`, with a suggestion),
operations on the wrong kind of value, comparisons that are never true
(`classify.kind == "bugfix"`), `when` and `switch` misuse, and `with:` blocks
that do not fit the host's parameter schema for the kind.

**Values that may be null.** A step is certain to have run only if it settles on
every path to the reader. Validation works this out from the graph: steps
before a fork, steps a join names, and steps every arrival saw. Anything
else may be null, and reading through it needs `?.` or `??`:

```yaml
- name: post
  action: github.post
  with:
    event: '${{ (report ?? approve).verdict }}'   # whichever ran
    note: '${{ report?.body }}'                    # null if approve ran
```

`outputs` are evaluated once every path has ended, over everything that
settled on any path. There a step is certain if no run can complete
without it: the start step, both sides of an unconditional fork, a step
every exit passes through. A step after a `when` edge, a switch case that
ends the path, or a catch may still be null.

A step's value on the paths only its `catch` leads to is `{error: {type,
message}}`, so a handler step reads `charge.error.message` directly. Where
a catch and a normal edge both lead, the value is either, so a field only
one of them has may be absent: read it with `?.` (`a?.error`, `a?.id`), or
give it a fallback (`a.id ?? ""`).
The same holds for any value that is one of several object shapes, such as
`a ?? b` over steps with different schemas, or the items of an
`each` with `continue_on_error`. A step's own `next` and `switch` run only
after it completes, so there it is always its output, even when its catch
loops back to it; its `with:` on a later visit may still see the last
visit's error.

When steps are alternatives one of which must have run (both branches of
a `match: first` or a `switch` converge on the reader), and none of them can
settle with a null value, Load tells the checker so: `a ?? b` over them is
not null, and so is `b` where `a == null`. Load cannot say it of a longer
read: `a?.v ?? b.v` still needs `?.` on `b`. Optional schema properties (not in `required`) may be null too, and a
null check narrows: `a.n != null && a.n > 3` and `a.n != null ? a.n : 0`
are fine.

`&&` and `||` return one of their operands, as in JavaScript, so
`a.name || "anon"` is a string, and `a.items && len(a.items) > 0` is not a
boolean (it may be the list). A value that may be of several kinds, such as
`a.name || 0`, cannot be used in arithmetic, comparisons or field reads, and
cannot be a `when` or a `switch`.

**The promise.** If a definition validates and every step's output matches
its schema, no expression fails at run time with a missing name or field, a
null, or a wrong kind. `soundness_test.go` holds the counterexamples found in
review; each is now rejected by `Load` or runs cleanly. Its
`TestOutsideThePromise` pins what the promise does not cover, and
`soundness_fuzz_test.go` checks the promise against random definitions:

- **Untyped values.** A step with no schema, a schema that names no kind
  (`{}`, `true`, or only `properties` or a `description`), `input` without
  an `input:` schema, and the undeclared fields of an object schema with no
  `properties` or with `additionalProperties: true` are unchecked, and so
  is everything read from them. `b.k` on an untyped `b` validates and can
  fail with a missing key or a null; `b.k ?? fallback` cannot fail on a
  missing `k`.
- **Values, not types.** A list index can be out of range (`a.items[0]` on
  an empty list fails), and functions can reject a value of the right kind
  (`int("abc")`, `1 / n` with `n` zero). Check the value first
  (`len(a.items) > 0 && ...`), use `try`, or move the logic into a step.
- **Parameters and outputs Load cannot prove.** Load checks `with:` and
  long-form outputs by type: kinds, required properties, nil, unexpected
  properties, and the enum values it can see. A number where the schema
  wants an `integer`, or a string where it wants one of an enum, passes
  Load unless it is a literal, and Apply catches it (see the end of
  [Schemas](#schemas)). A step with no `with:` is checked as `with: {}`.

Joins are checked separately, with their own limit ([Joins](#joins)).

### Schemas

Schemas are a JSON Schema subset: `type` (one or a list; `null` makes the
value nullable), `properties`, `required`, `items`, `enum`,
`additionalProperties`, `default`, `description`, and `$ref` (or a bare
name) to a schema under `schemas:`. A `$ref` is the schema it names: only
`description` and `default` may sit beside it. The schema `true` accepts
anything, like `{}`; `false` accepts nothing and is rejected. Two rules lean
toward catching mistakes: expressions may read only declared properties
unless `additionalProperties` is true or a schema, and at run time
undeclared properties are allowed unless `additionalProperties` is false.
An object schema with `properties` and no `additionalProperties` is a
closed type, so where Apply keeps a value it validates, the undeclared
properties are dropped: nothing reads them, and they cannot reach a schema
that forbids them.

Each schema becomes an expression type by Risor's mapping of JSON Schema,
with what Apply does to a value before expressions read it (undeclared
properties of a closed object dropped, absent properties filled with their
default or null):

| Schema | Type | Reading it |
| --- | --- | --- |
| no schema, `{}`, `true`, or no `type` or `enum` | unchecked | anything validates |
| `string`, `boolean` | that kind | |
| `number` | `float` | |
| `integer` | `int` | a whole number; Apply checks integer-ness on values |
| `{type: [string, number]}` | `float \| string` | only what every kind allows: `==`, storing it, passing it on |
| `{type: [string, "null"]}` | `string \| null` | needs `?.`, `??` or a null check |
| `{enum: [a, b]}` | `"a" \| "b"` | comparisons outside the enum are errors |
| `{enum: ["x", 1, null]}` | `int \| "x" \| null` | literal types are strings only: a number in an enum is its kind |
| `{type: string, enum: [a, 1]}` | `"a"` | only values the type allows count |
| `{type: string, enum: [1]}` | `never` | no value is valid; an absent optional property reads as null |
| `{type: array, items: T}` | `T[]` | `items` absent: a list of unchecked values |
| `{type: object}` | `map<any>` | kind and null are checked, its fields are unchecked |
| `{type: object, properties: ...}` | an exact record | only declared properties; one not in `required` and without a `default` may be null |
| `additionalProperties: S` | a record whose other fields are `S` | an undeclared field may be absent: read it with `??` (`a.k ?? 0`) or `?.` |
| `additionalProperties: false`, no properties | `{}` | no fields to read |

A required property must be present and not nil unless its schema allows
nil (`type` includes `null`, or `null` is in an allowed enum). A declared
property that is absent reads as its `default`, or as nil without one, also
inside values under `additionalProperties` and in list items. Defaults
apply where Apply validates a value it keeps: the input and step outputs.
A `default` on a required property is used only when its schema allows
nil and the value is nil. A value with an `enum` is kept as it is: the
enum lists it exactly, so no defaults apply inside it.

Refs must not form a cycle: an alias cycle (`a: b`, `b: a`) names no
schema, and a recursive schema (a tree node whose children are nodes) has
no finite expression type. Both are rejected. A schema's form with refs
inlined, which is how hosts receive it as `Command.OutputSchema`, is
limited to 10,000 nodes. `Load` resolves refs into its own copy of every
schema, including the ones a host returns from `KindSchemas`, which are
never modified, so one host schema can serve many definitions at once. A
schema taken from a loaded definition, such as a child's `Input` or a
step's `Command.OutputSchema` in process, keeps its refs bound to that
definition's schemas.

At run time Apply enforces the same contract: the input is validated at
Start (`ErrInvalidInput` to the host), params at dispatch (the step fails
with `invalid_params` and is never dispatched), step outputs on completion
(the step fails with `invalid_output`, not retried), and run outputs with a
schema when the run completes (the run fails with `invalid_output`).

## Canvas

`canvas` keeps what a visual editor draws around the steps: **groups**,
named boxes an author can collapse to one node to hide detail, and
**notes**, free text that explains the diagram. Like a step's
[`layout`](#layout), it changes nothing about a run, but it is part of the
document and so of its hash.

```yaml
canvas:
  groups:
    - name: intake
      description: Fetch the change and decide what kind it is.
      steps: [fetch, route]
      layout: {x: 0, y: 0, width: 420, height: 180, collapsed: true}
    - name: review
      steps: [lint]
    - name: approvals          # inside review
      parent: review
      steps: [approve, merge]
      layout: {x: 40, y: 260, width: 300, height: 140}
    - name: wrap_up
      steps: [page, cleanup]   # on_failure and finally steps may be grouped too
  notes:
    - text: "**Why two passes?** Lint runs again after a revise."
      x: 460
      y: 20
      width: 220
    - text: Retries for up to an hour.
      x: 0
      y: 70
      attach: fetch
```

A group has a `name`, an identifier unique among groups and not a step's
name, so one name means one thing on the canvas. `description` (text) and
`steps` (step names from `steps`, `on_failure` or `finally`) are optional;
a group may be empty. A step is in at most one group. `parent` puts a group
inside another one, and only one level deep: a parent has no parent of its
own, and a step listed in the inner group is drawn inside both. `layout` is
the box: `x`, `y`, `width` and `height` are required, the sizes greater
than 0, and `collapsed` (default `false`) is how the editor first shows it.

A note has `text`, which may be Markdown and must not be empty, and `x` and
`y`. `width` and `height` are optional and greater than 0; without them the
editor sizes the note. `attach` names a step or group the note moves with;
`x` and `y` are then an offset from that node's position.

Load reports an unknown key anywhere in `canvas`, a value of the wrong
type, a missing or bad name, a duplicate group name, an unknown step, a
step in two groups, an unknown or nested-too-deep `parent`, and an `attach`
that names no step or group. It exposes the canvas as `Definition.Canvas`
and `MarshalJSON` returns it as written.

## Limits

A run keeps step values in its state because expressions read them. The
caps belong to the host, not the document: it passes
`workflow.WithLimits(workflow.Limits{...})` to `Load` (the postgres host:
the store's `WithLimits` option, used for every definition it loads), and
`Definition.Limits()` reads them. They do not change the definition's hash.

- `MaxOutputBytes` (default 256 KiB) caps one value: a step's output or a
  `set` or `expr` value, as JSON. A larger one fails the step with
  `output_too_large`.
- `MaxStateBytes` (default 8 MiB) caps what the run holds at once: every
  kept output, `set` or `expr` value and `each` item list, decision and
  approval answers, and the params of a held job (`State.Bytes`). A value
  that would exceed it fails its step with `state_too_large`.

What a run holds is what it can still read, not everything it has done. When
a loop goes round again, a step's new visit supersedes the old one once it
settles, and the old visit is dropped from the state along with its bytes. A
path that has not moved on keeps the visit it saw, and the run outputs see
the latest visit of each step: the one in the latest pass of the loops
before it, so a later pass wins even on a branch that ended without
rejoining. So a run's state is bounded by its latest passes, and a loop
whose values fit twice under the cap can run indefinitely: a poll and
`sleep` loop that runs for months holds one poll's output (two while the
next poll's result arrives). Results delivered for a dropped visit are
ignored like any late result. The state is therefore not a history; hosts
keep their own (the postgres host's `steps` and `events` tables).

Paths are bounded the same way. A path that has ended, holds no visit and
is not an ancestor of a live path is dropped, and its readable values stay
in the state. A loop that forks every pass stays on one path, so a poll loop
that forks a notification each pass keeps a few path records, however long
it runs. Path bookkeeping is not counted in `MaxStateBytes`. A loop whose
returning branch is not the one the graph prefers (a branch that ends on a
`when`, or comes back only through a `catch` route, while another carries
the loop) moves to a child path once and then stays there. Each time the
branch that comes back changes, the loop moves to a child path again, so a
loop whose returning branch changes on every pass grows by one path record
and one ID segment per pass. A join on the way back that names the
returning branch avoids that.

## Validation

Besides shape, expressions and types, `Load` rejects: unknown `next`,
`switch`, `catch` and `join` targets; unknown schema names and the schema
`false`; steps unreachable from the start step; steps in `steps` without a
name, steps sharing one, and [reserved names](#reserved-names); an edge,
switch case or catch with no target, and a target listed twice in one edge
list, case or default; under the default match, an edge without `when`
after a conditional one ([Routing](#routing)); a join naming a step that is
not upstream of it in the same loop pass, or that a path can skip
([Joins](#joins)); a join in a loop with more than one entry step; a cycle
with no `max_visits` or `sleep` step; modifiers on kinds that do not take
them; a `wait` without `timeout`; `on_failure` and `finally` steps with
`next`, `catch`, `each`, `join`, `sleep` or `wait`; a `finally` step
reading `error` or a finally step that runs after it; a
[decision](#decisions) that is malformed, outside `when` and `switch`, or
on a host without the `decision` kind, and a step of that kind; and kind
config errors from `Kinds.ValidateConfig`. It also checks a step's
[`layout`](#layout) and the [`canvas`](#canvas).
