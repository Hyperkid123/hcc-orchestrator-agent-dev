# HCC Orchestrator HyperShell migration draft (REHOR-282)

Status: preparation only. This draft prepares the `hcc-orchestrator-config`
dispatcher profile. It does not enroll this repository in the dispatcher,
publish or promote an image, change app-interface/GitOps, deploy anything, or
authorize a cutover. REHOR-187 (OpenCode runtime on the classic Deployment) is
closed historical context; this draft changes no legacy runtime behavior.

The legacy `deploy/template.yaml`, its KEDA `ScaledObject`, NetworkPolicies,
and app-interface registration are untouched.

## Profile changes

- `instance/hcc-orchestrator-config/agent/instance.yaml` declares the
  dispatcher profile fields: `image` (repository + `latest` tag, matching
  fleet convention),
  top-level non-secret `env` identity (`BOT_INSTANCE_ID`, `BOT_LABEL`,
  `BOT_BOARD_NAME`, `BOT_JIRA_PROJECT`, `BOT_CONFIG_PATH`,
  `BOT_EXECUTION_ENGINE`), explicit `preflights`
  (`gh-pr-status`, `gl-mr-status`, `jira-kanban` with the legacy inputs
  `project=RHCLOUD`, `label=hcc-ai-orchestrator`, statuses
  `New/Backlog/To Do`), and a `schedule` mirroring the legacy KEDA window
  (Mon–Fri 09:00–23:00 Europe/Prague). Source of the live values: the
  app-interface SaaS file `hcc-orchestrator-agent-dev-deploy.yml` parameters
  plus the legacy template defaults.
- `dev-bot` gitlink moves `d975996` → `394edfd` → `6b4f296` → `f23332e` →
  `d33b895` → `463ec7c` (top-level profile `env` support, dispatcher profile
  discovery with required `image`, registered TypeScript preflights, KEDA-style schedule
  evaluation — the `a113ed3` state originally proposed by konflux PR #27 —
  plus the merged rehor PR #678 fixes: the deployment-provided Jira bot
  identity as the default for the shared sprint/kanban preflights, and the
  browser preset screenshot upload helper wired to the service gateway
  (capability retained; not a cutover gate for this profile) — the
  merged rehor PR #679 change: the profile's approved non-secret `env`
  reaches the registered TypeScript preflights as one read-only `instanceEnv`
  unit — `f23332e`, which adds rehor #680 (more registered TypeScript
  preflights), #681 (tier-2 sandbox secret rendering), #682 (runner identity
  header encoding fix), #683 (Grype Brotli fix), and #688 (sandbox env
  delivery) — and `d33b895`, a merged rehor `master` revision with selected
  changes after `f23332e` through rehor #714 that matter to this profile:
  the runtime-agnostic GitLab transport guidance (#695) and retry
  hardening for the GitHub release downloads (`tini` binaries) during
  image builds (#706). `463ec7c` adds only rehor #709 (dashboard instance
  search by Jira label and short handles) and #713 (defer Jenkins recovery
  on partial snapshots and add safe preflight diagnostics) over `d33b895`;
  neither changes this profile's declared preflights (`gh-pr-status`,
  `gl-mr-status`, `jira-kanban`) or its configuration. The profile-declared
  egress, per-profile services gateway, and preflight parameter secret
  rendering added in that span are additive and unused by this profile.
  `463ec7c` is the source pin for this draft, not a claim
  about the deployed image: the stage dispatcher was observed at `d33b895`
  on 2026-12-03 and later at `463ec7c` (rehor #713) after app-interface
  !221858 merged, and it strictly contains `d33b895`, `f23332e`, `6b4f296`
  (rehor #679), `394edfd` (rehor #678),
  `a113ed3` (rehor #674), and `9744f72` — the dev-bot revision proposed by
  konflux PR #27 as of 2026-12-03. Konflux PR #27 has since advanced to
  this same `463ec7c` gitlink, so both PRs now carry identical `dev-bot`
  trees. That overlapping file has the same content on both sides, so Git
  merges them cleanly; whichever lands first makes the other's gitlink hunk
  redundant. Drop that hunk when rebasing — never roll the gitlink back to
  an older revision.
- Model tiering on the existing native roles (no roles added, no prompts
  duplicated, permissions untouched):
  - `orchestrator-coordinator` stays `rehor-openai/gpt-6.1-sol` (coordination).
  - `backend`, `frontend`, `clowder-v2-migration-kessel` move
    `gpt-6-luna` → `gpt-6.1-terra` (substantial implementers).
  - `clowder-v2-assessment` moves `gpt-6-luna` → `gpt-6.1-terra` (its G1–G4
    gate classification, decision-required blocking rules, and auth semantics
    are substantial decision work).
  - `analyst` stays `gpt-6-luna` (bounded, cursory-by-default read-only scan).
  - `opencode-deployment.json` declares `gpt-6.1-terra` (packaged runtime
    default; absent from this instance's catalog until now). Proxy stage
    allowlist already includes it
    (`OPENAI_ALLOWED_MODELS=gpt-6.1-sol,gpt-6-luna,gpt-6.1-terra`).

## Observed business scope

This dispatcher profile follows the scope the legacy instance actually
exercised, not every capability the tooling happens to configure. Evidence
from the retained history (bounded sample, not a complete record):

- 3428 retained cycle summaries and 26 sampled transcripts show no UI or E2E
  work; 81 labeled Jira issues contain zero `repo:insights-chrome` entries.
- The shared fork account means real insights-chrome UI/E2E PRs are
  attributed to `hcc-ai-bot` (Framework), not to this orchestrator.

Caveat: this is bounded, sample-based history — a previously completed audit
did not sample older history — so it demonstrates absence of UI/E2E
responsibility in the observed corpus, not that UI work can never occur.
Consequently no new Vault/SSO or browser-egress change is warranted for this
migration, and UI/E2E must not be turned into a cutover gate merely because
the browser tooling is configured. The `browser` and `patternfly-mcp` presets
and the existing agent roles stay as configured; this draft removes no
capability. If UI/E2E responsibility is ever intended, treat it as a separate
explicit decision with its own auth, egress, and verification gates.

## Gates before cutover

1. Rehor core: rehor PR #678 (bot-assigned Jira intake, sandbox screenshot
   uploads) is merged as `394edfd`, rehor PR #679 (instance env to preflights
   as one unit) is merged as `6b4f296`, and the pin now sits at `463ec7c`, a
   merged rehor `master` revision and the source pin for this draft; it adds
   rehor #709 (dashboard instance search) and #713 (partial-snapshot Jenkins
   recovery and diagnostics) over `d33b895`. The
   stage dispatcher was observed at `d33b895` on 2026-12-03 and later at
   `463ec7c` (rehor #713) after app-interface !221858 merged; the gate is a
   deployed stage revision that is `463ec7c` or a compatible descendant
   (the exact pin itself is compatible), not equality, so recheck the
   running revision before enrollment. Still required: rebuild and promote this repository's runner
   image from the same revision with the OpenCode V2 closure. The profile
   deliberately keeps the `latest` image tag, matching fleet convention:
   before enrollment, confirm `latest` resolves to the promoted build
   containing the merged compatible profile and runtime, and record the
   resolved digest as evidence, repeating the check whenever the tag or
   the profile changes. The dispatcher profile accepts only
   `repository:tag` (no `@digest` form); a tag is mutable, and upstream
   `main` configuration can advance ahead of the image during
   build/promotion lag, so the recorded digest is drift evidence, not a
   guarantee. A green Konflux build is not by itself proof of a deployed
   or promoted image — verify the promoted quay tag and the running
   staging revision before relying on either fix.
2. Model and services auth: verify the dispatcher's model gateway route
   allows `gpt-6.1-sol`/`gpt-6.1-terra` for this agent, and complete the
   authenticated services gateway setup for Jira/GitHub/GitLab (including the
   REHOR-254 risk decision) before enabling live preflights. The `jira-kanban`
   bot-assigned candidate pass is dispatcher-side: the deployment provides
   `BOT_JIRA_EMAIL`, rehor #678/#679 pass it through the run context (the
   `jiraEmail` wiring and the whole approved instance `env` as the
   `instanceEnv` unit) as the default identity, and this profile deliberately
   declares no `with.email`
   override (an explicit non-blank one would still win). Without the
   deployment identity, candidate selection stays unassigned-only.
3. Runner boot and backend workflows: validate that the runner image boots
   and resolves this profile (registry/discovery, baked `BOT_CONFIG_PATH`)
   inside a HyperShell sandbox, plus `node`/`go`, MCP exposure, native
   subagents, and skills, and validate the relevant backend workflows in an
   approved test context. The `browser` and `patternfly-mcp` presets and the
   existing roles remain configured as they are — this migration removes no
   capability. UI/E2E work is not part of the observed scope (see above), so
   stage-authenticated UI/E2E and screenshot-upload verification are not
   cutover gates; if that scope is ever adopted, it needs its own explicit
   decision and auth/egress review.
4. Runtime layout: the stage dispatcher was observed running with
   `AGENT_DISPATCHER_RUNTIME_LAYOUT=private` (runtime source
   `/opt/rehor/app`, parent `/tmp`) on 2026-12-03; recheck the deployed
   layout immediately before enrollment. An independent preflight audit
   confirmed this profile loads correctly from the baked `BOT_CONFIG_PATH`
   under the private runtime, while a legacy runtime without
   `BOT_CONFIG_REPO` can silently fall back to `jira-sprint`, so this
   repository's runner image must be built and verified private-layout
   ready before enrollment. Not every dispatcher or runner image supports
   the private layout — verify the deployed configuration instead of
   assuming it.
5. Legacy shutdown: scaling the legacy deployment to zero is not durable on
   its own — an active `ScaledObject` will resurrect the Deployment. Add and
   merge the durable KEDA pause (`paused-replicas: "0"`) through draft PR #30
   and app-interface !221871, then verify the `ScaledObject` reports
   `Paused=True` and the legacy pod count is zero. This durable pause, not a
   one-off replica scale, is the prerequisite for enrollment; verify it
   immediately before !221872 enrolls this repository in the dispatcher.
6. Live workflow: run a no-work cycle (no sandbox starts) and one
   representative jira-kanban work cycle in an approved test context, covering
   claim, implementation, PR creation, feedback, and cleanup. Never run the
   dispatcher and the legacy deployment against this instance at the same
   time.
7. Human review of the profile diff, identities, schedule, model routing,
   image reference, and rollback readiness. app-interface/GitOps enrollment is
   a separate change.

## Rollback

Order matters. First remove this repository from the dispatcher's configured
repository list and let in-flight sessions drain. Only then remove the KEDA
pause from the legacy deployment (revert the `paused-replicas: "0"` change from
PR #30 / app-interface !221871) and verify the `ScaledObject` leaves
`Paused=True` and the cron window resumes the legacy replicas as expected.
Restoring replicas while the dispatcher still lists this repository would run
both runtimes against the instance. Keep the previous runner image and the
legacy deployment (including the KEDA window and image digest) available. The
legacy deploy template is untouched by this draft, so no template rollback is
required.
