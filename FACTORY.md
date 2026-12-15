# The factory

Four coding-agent seats in one BAND Desktop room. The seats may share
a runtime and a model; what separates them is the mandate each one
works under (`mandates/`). The mandates are generic on purpose: point
this band at a different problem and nothing in them needs to change.
Everything specific to a job travels in the job message posted in the
room, never in a mandate.

## The band

| Seat | Mandate | Owns |
|---|---|---|
| Coordinator | `mandates/coordinator.md` | The plan, work split, ordering, blocked calls, final report |
| Builder | `mandates/builder.md` | Core product code and its tests |
| Checker | `mandates/checker.md` | Independent checks against the requirements, verdicts |
| Integrator | `mandates/integrator.md` | Product surface, packaging, room record, delivery checklist |

Harness and model per seat are the first lines of each mandate file,
filled in with the exact values the room shows when the seats are
created. A seat on a harness whose sessions the usage tool cannot
read reports its model, tokens or time, and spend here instead.

## Why four seats, and why these four

Three seats is the floor the event sets. The fourth seat exists
because review and surface work are real work, and a band where one
seat writes everything and another only applauds does not share the
load. Here the builder owns the core mechanism, the integrator owns
the surface a person actually touches plus delivery, the checker owns
the verdict, and the coordinator owns the plan. Two seats write code,
one seat can say no with evidence, and one seat keeps the whole thing
ordered. That split is also what makes the room record readable:
handoffs carry the whole task, verdicts name the revision they ran
against, and a rejection shows what changed because of it.

## How work moves

```text
job posted in room, mentioning the coordinator
  -> coordinator posts direction lines and the ordered plan
  -> work items to builder and integrator, each handoff carrying
     the complete requirements for that item
  -> builder and integrator hand finished items to the checker with
     the committed revision, commands run, and raw results
  -> checker reruns checks from a clean state and reviews against
     the requirements, verdict pass, fail, or blocked
  -> fail: the finding goes back through the room, the fix returns
     the same way; three failures on one item marks it blocked with
     the full history recorded
  -> all items passed or blocked with reasons: integrator walks the
     delivery checklist with evidence, coordinator posts the final
     report naming the delivered revision
```

Rules that keep the factory dark, meaning no human steering:

- A seat acts only when mentioned by its exact handle. Every handoff
  mentions exactly the next seat, and the coordinator adds every seat
  to the room before the first handoff.
- No seat waits for a person, and no seat asks a person for
  clarification, approval, or a decision during a run. Ambiguity is
  recorded, the reversible reading is chosen, and the assumption is
  stated in the room. If the band cannot proceed, the coordinator
  records the blocker and the evidence as the outcome.
- One writer per area: builder writes core code, integrator writes
  surface and packaging, coordinator writes the plan record, checker
  writes nothing but verdicts.
- A claim without a command and its raw result is not a handoff.
  Verdicts name the committed revision they ran against.
- Commits land in small steps with plain messages as work passes.
  History is never amended, rebased, or squashed; the trail from room
  discussion to commit is the evidence the work was the band's.
- Each part of a job is built from its own requirements, starting
  from the previous part. Requirements for a later part stay closed
  until the current part is final, and a finished part does not
  change once a later part opens.
- Parallel work runs in parallel, such as review while checks run.
  One check run at a time; parallel check runs overload the machine
  and produce timeouts that look like failures.

## How the factory catches bad work

Three layers, because each one alone has a known hole.

1. The builder builds to the specification, not to the sample checks
   that ship with a job. Sample checks show each surface once. The
   builder is required to ask what they never asked for: boundary
   values, concurrent and repeated requests, restarts, and state
   that must survive them.
2. The checker does not trust the builder summary. It reruns checks
   from a clean state against the committed revision, reviews against
   the requirements rather than the samples, and audits the surface
   at desktop and phone widths. Dead controls, invented figures, and
   template-looking screens fail an item the same way a failing test
   does.
3. Repair is capped. The same repair failing twice stops blind
   variation; the third failure on an item marks it blocked with the
   full history, and the band moves to work that does not depend on
   it. A blocked item with evidence is a result. A quietly widened
   scope is not.

What this does not catch: a requirement every seat misreads the same
way. The direction lines and the checker's requirements-first reading
order are the counterweight, and they are not proof.

## Product standard the mandates encode

The grade of a serious financial product that strangers trust with
real work. A small design system decided once and reused: one neutral
color ramp, one accent used rarely, three text roles, spacing and
type scales, shared components for tables, forms, dialogs, and
status. Numbers use tabular figures, aligned in columns, one format
per screen. No hue gradients, gradient text, glow, colored shadows,
emoji icons, or looping motion. Every control works; every view
handles empty, loading, error, and success; layout holds on a phone;
keyboard focus is visible. Figures are real, derived, or labeled as
sample data. Invented metrics, customers, and testimonials never
ship. Copy says what the product does in words that would not fit a
different product.

## Stand it up yourself

1. Create a free BAND account and install BAND Desktop.
2. Install one coding-agent harness BAND supports and sign in to it,
   or connect a model provider. BAND does not provide model access;
   each seat runs a harness already signed in on the machine.
3. Create four seats named Coordinator, Builder, Checker, and
   Integrator. Paste each seat's mandate from `mandates/` into it,
   after replacing the harness and model lines with the values that
   seat actually runs.
4. Set each seat's working directory to the result repository and
   its permission mode so file edits and test commands inside that
   folder run without a human prompt. Prove that with a toy job
   before a real one: a seat that stops at 03:00 to ask permission is
   a run steered by waiting.
5. Confirm direct messages by handle reach each seat and each seat
   can reply. Run the readiness checks until they report ready.
6. Post one job message mentioning the coordinator, carrying the
   complete requirements, then stop typing. Record the room, download
   the full session at the end, and read it before committing it
   anywhere public.

## Costs and time

Measured, not estimated, and filled in as the run happens. Until the
submitted run exists, the honest entries are the preparation costs.

- Preparation before kickoff: mandate design, a generic-mandate
  checker, and a container-first skeleton were built and tested on
  11 to 12 December 2026. The checker reported 0 findings on all four
  mandates, and a deliberately task-specific copy failed with 4
  findings, which is the control that shows the checker can fail.
- Model spend: zero so far. The intended route is free-tier models.
  A free model route was smoke-tested from the build machine on
  12 December and refused every prompt with a free-limit error, so
  that route is unproven until a prompt actually answers on the host
  the band runs on. The fallback is another free harness sign-in.
  Whichever route the seats run, the mandate headers and this section
  will name it with measured tokens or time.
- Host: a Linux virtual machine, chosen because it can stay on.
  Known limits: memory is tight with other work sharing the machine,
  and there is no container daemon on it yet, so clean-container
  proof needs the daemon installed or a CI run on the public
  repository.

## The run

Filled in from the room record after the submitted run. Nothing here
is written ahead of the evidence.

- Room: not created yet.
- Job dispatched: not yet.
- Stages: none started.
- Human input during the run: none, because no run has started.
- Reused open-source libraries, models, earlier tools: the mandates
  and checker from the preparation pack; anything else the band
  reuses will be declared here by name.
