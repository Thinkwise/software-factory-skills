# Model tiering and subagent delegation

Match the model to the kind of work. Judgment and design go on the strongest model. Executing an
approved plan goes on a mid-tier model, and mechanical fill-in goes on the smallest one. Delegated work
also keeps tool output out of the main context, so a long build lasts longer before the session limit.

## Tier per kind of work

| Tier | Work |
|---|---|
| **Opus / Fable: main thread** | goal anchoring and the `thinkwise-sf-build-planner` interview and plan; logic placement and any other design decision; diagnosing an unexpected refusal or a failed batch; the propose phase of `thinkwise-sf-unit-tests`; `thinkwise-sf-tsql-reviewer` reviews of non-trivial logic; PostgreSQL migration triage; `thinkwise-skill-maintenance` (always inline) |
| **Sonnet: subagent** | running one approved plan step or object graph (data model batch, task, process flow, view, cube, scheduler, menu, report, role, conditional layout, web connection); writing control-procedure or subroutine SQL from a settled spec (Haiku for trivial fragments, Opus for complex logic; see "Writing code"); building approved unit tests |
| **Haiku: subagent** | filling `transl_object_transl` rows, plurals and subname translations from settled source text; assigning icons from an approved mapping; editing `role_*_overview` rows from an approved rights matrix; read-back checks and the translation-completeness query; polling a generation/deployment job; bulk mechanical edits (`order_no`, renumbering) |

A step whose content is still open, such as wording the user hasn't confirmed or a choice between
designs, belongs to the main thread, whatever its size.

## Writing code: tier by complexity

Pick the tier per control procedure or subroutine, by how hard the logic is, not by default.

| Tier | Code |
|---|---|
| **Haiku** | a fragment fully settled by its spec, with no design choice left; about 20 lines or less; at most one lookup. For example: a Layout that hides or locks columns on one status value, a Default that copies or derives one value, a Badge that counts with one filter, a Context that enables a task on one column. |
| **Sonnet** | ordinary multi-statement logic: Defaults with joins or lookups, Handlers, Triggers, task procedures that insert or update 2–3 tables, views, subroutines with a clear parameter contract, dynamic (SQL) assignment code that follows a pattern already in the model |
| **Opus / Fable: main thread** | set-based algorithms (scheduling, allocation, recursive CTEs); transactions, locking or concurrency; heavy queries behind a per-row concept (Default, Layout, Context, Badge, Change detection, Trigger); PostgreSQL or other dialect ports; dynamic SQL that generates code across many tables; a spec with an open question; fixing a procedure whose failure cause is unknown |

- **Escalate instead of retrying.** Code that fails generation, validation or its unit test twice moves
  one tier up. Don't make a third attempt on the same tier.
- **Tier each procedure in the plan.** The plan's tier tag applies per control procedure, so a plan can
  send eight simple Layouts to one Haiku subagent and keep an allocation algorithm on the main thread.
- **The delegation threshold still applies** (see "When delegation pays off"). A single simple fragment
  with one write and one read-back is a borderline case: delegate it to Haiku only if it adds no
  design question. Several simple procedures grouped into one Haiku subagent always pay off.

## When delegation pays off

Two costs set the break-even:

- **Subagent startup.** A subagent costs about 65K tokens before it does anything: ~40K for the system
  prompt and tools, ~25K for its skills. Writing the brief and reading the result back adds a few
  thousand tokens on the main thread.
- **Inline cost per call.** Every inline tool call re-reads the whole main context, and its result
  stays in the context for every later call. A call on a 200K context costs about five times as much as
  one on a 40K context.

So the bigger the main context, the sooner delegating pays off. Count the step's expected **tool
calls**, not its records: writes, read-backs and lookups. A batch of 30 records in one
`stage_and_commit_resources` call plus 2 read-backs is 3 calls.

| Main context now | Delegate to Haiku from | Delegate to Sonnet from |
|---|---|---|
| **Small:** under ~80K; the session just started and one or two skills are loaded | 2 calls | ~10 calls |
| **Medium:** ~80–150K | 2 calls | ~6 calls |
| **Large:** over ~150K; a long build with several skills and many query results | 2 calls | ~4 calls |

A subagent usually needs more calls than the main thread for the same step (1.5–2× in tests): it
rediscovers field names and keys that the main thread already knows. The Sonnet column includes that.

- **Estimating the size.** You don't see the exact count; estimate it.
  - A loaded SKILL.md is about 5–25K tokens.
  - A large query result or entity definition is 2–30K.
  - An hour of building is usually past 150K.
  - After a compaction the context starts small again.
- **Below the threshold, do the step inline.**
- **Haiku is nearly free.** Its startup costs a fortieth of the same tokens on Opus. The real cost of a
  Haiku step is writing its brief and reading its result on the main thread. Any mechanical read-back,
  fill-in or polling step of 2 or more calls is cheaper delegated; a 1-call step stays inline.
- **Always delegate a loop.** A polling or read-back loop of unknown length goes to Haiku at any context
  size.
- **Group steps of the same tier.** Give consecutive steps of one tier to one subagent rather than one
  each, so you pay the startup once.

The thresholds come from a measured session on Opus 5.5, Sonnet 5.5 and Haiku 5.5 list prices
(2026-12-15). Price ratios between the tiers are the best available proxy for session-limit usage.

## Mechanics (Claude Code)

- Use the `Agent` tool with `subagent_type: general-purpose` and an explicit `model` (`sonnet` or
  `haiku`). Never use `fork`, because a fork always runs on the parent's model.
- **A read-only Haiku step may use `subagent_type: Explore` without skills.** This covers read-backs,
  inventories and job polling.
  - It starts at about 26K tokens instead of 65K, and it cannot write anything.
  - Put the read rules it needs into the brief instead of skills:
    - filter on `model_id`/`branch_id`;
    - no `get_entity_definition`/`get_domain_definition`; use a `$top=1` sample for field names;
    - read long text by key;
    - the entity sets and fields to use.
  - Any step that writes keeps `general-purpose` with its skills, for the write hazards.
- This file is the skill instruction that permits naming a model costlier than the session's own. Use
  that only for the main-thread work in the table above, such as diagnosing a failure that a
  lower-tier session can't settle.
- Independent steps may run as parallel agents in one message. Keep base's limits: about 5 parallel
  reads, and one code-group generation per branch at a time (branch lock 4).

## Brief contract

Every subagent prompt carries:

1. the connector, its profile and domain layout, and the `model_id`/`branch_id` pinned in base §1;
2. `branch_rdbms_type`/`branch_appl_lang` if they are already resolved;
3. the exact approved step and its records, in write order (parents first, properties ordered per base);
4. the sibling skill(s) to load with the Skill tool before writing;
5. the return shape: `committed[].location` per record, the read-back values of the written fields, and
   `stopped_at` with its result on a failure.

## Guardrails

- **Approval stays with the main thread.** Delegated writes are covered by the plan the user approved,
  never by anything the subagent decides.
- **A subagent never asks the user and never makes a design decision.** On a decision the plan doesn't
  settle, or on a refusal it can't fix by ordering or keying, it stops and reports back. The main
  thread then decides, or asks the user (ask-don't-default still holds).
- **Check shared translations before a fill-in.** A `transl_object` is keyed by object id and type, not by
  its parent, so a column such as `title` can share an existing translation with other tables. Before
  handing translations to a subagent, list only the `transl_object` rows the build created. Leave a
  shared one out, or settle its wording with the user first.
- **The main thread verifies.** Spot-check the returned read-back against the plan before marking the
  step done, then post the progress line from base's "Plan as numbered steps" rule.

## Session on the wrong tier

When a raw goal (a `thinkwise-sf-build-planner` trigger) arrives in a Sonnet or Haiku session,
recommend switching with `/model opus` (or `fable`) before the interview starts. Say it once. If the
user declines, continue on the current model. Never delegate the interview itself: a subagent can't
talk to the user.

## claude.ai / ThinkIT

There are no subagents here. Recommend a model per phase in plain text (Opus or Fable for the
interview and plan, Sonnet for the build), then continue inline.
