# Pantry Tracker — Claude operating notes

Standalone Android Kotlin/Compose app for whole-number kitchen inventory.
Two Gradle modules: `:app` (the Android app) and `:detekt-rules` (a pure-JVM
module holding the custom detekt rule set — see the ErrorTone note below).
Latest release: v1.4.0 (2026-06-02). All releases ship as signed sideload
APKs on GitHub Releases — note v* releases are immutable (asset must be
attached at creation; see SHIPPING.md). CHANGELOG.md holds per-version history.

This file is loaded into every Claude Code session in this repo. Keep it
high-signal — pointers, not duplication of the source-of-truth docs.

## Hard governance rule: only humans merge to develop or main

The repo follows **GitFlow**: `develop` is the integration branch + default,
`main` is release-tagged/production. **Every change reaching `develop` OR
`main` MUST go through a PR that the human merges** (one carve-out, below).
Claude may open PRs, push to feature branches, dispatch review subagents,
post + resolve inline threads, create tags, build APKs, and create GitHub
Releases — but MUST NOT invoke `gh pr merge` or `git push origin
develop`/`git push origin main` (or any equivalent that lands code on either
protected branch). No exceptions for
one-line reverts, "UAT-verified" hotfixes, wrap-up phases, or ambiguous "do
the rest" / "continue" instructions. When in doubt, ASK before merging. The
audit-trail gate is the human's explicit click on "Merge pull request".

**Standing carve-out (2026-08-24, #297):** Claude MAY merge a **Dependabot-
authored PR based on `develop` with every check green**, without asking —
after the normal review verdict is posted. Nothing else: not `main` in any
form, not a human-authored PR, not a pending or failing check.
**Never from the shell.** `.claude/hooks/block-dangerous-bash.sh` refuses every
shell merge unconditionally. The carve-out runs through the GitHub MCP
**`merge_pull_request`** tool, whose owner/repo/number are typed parameters
rather than parsed text — the only path with no command-parsing problem to get
wrong. A hook gate was tried and abandoned; see #297 for why three rounds of
adversarial review could not close it.

The conditions are therefore **verified by Claude, not by machinery**. Check all
five against `gh pr view <N> --json author,baseRefName,state,isDraft,headRefName,mergeStateStatus`
before calling the tool, and abort on any miss:

| | Required |
|---|---|
| `author.login` | `app/dependabot` (GraphQL) or `dependabot[bot]` (REST) |
| `baseRefName` | `develop` — **never** `main` |
| `state` / `isDraft` | `OPEN` and not a draft |
| `headRefName` | starts `dependabot/` |
| `mergeStateStatus` | `CLEAN` — **not** `gh pr checks` rc=0, which only means "nothing that has *posted* is failing" |

Post the review verdict on the PR first; the merge is the last step. Regression
suite for the hook: `bash .claude/hooks/test-block-dangerous-bash.sh`.

## Commands

```bash
./gradlew :app:assembleDebug          # debug APK (auto-signed with debug keystore)
./gradlew :app:assembleRelease        # release APK (needs the 4 keystore props — see below)
./gradlew :app:test                   # JVM unit tests (JUnit 4, Robolectric, Turbine)
./gradlew :app:detekt                 # static analysis; CI gates on this
./gradlew :app:lint                   # AGP Lint
./gradlew :app:dependencies --write-locks   # regenerate app/gradle.lockfile (tracked on develop; see SHIPPING.md for the release-tag regen step)
```

## Working conventions

### PR review

**Every PR opened in this repo goes through the multi-agent review cycle.**

- **Issue tracker:** <https://github.com/DocGerd/pantry-tracker/issues>
- **Branch naming:** day-to-day branches are `<type>/<tracker-id>-<slug>`,
  cut off `develop` and PR'd into `develop` (`--base develop`) — e.g.
  `chore/sr-26-claude-md`, `security/v1-final-hardening`. Types in use:
  `chore`, `docs`, `feat`, `fix`, `security`. GitFlow also uses
  `release/<version>` (off `develop`, PR'd into **both** `main` and `develop`,
  then tag `main`) and `hotfix/<slug>` (off `main`, back-merged into
  `develop`). See [`CONTRIBUTING.md`](CONTRIBUTING.md#workflow-gitflow).

Workflow:

1. Open the PR with a linked issue in the body — no PR ships without one. If
   none exists, `gh issue create` first. Use `Closes #N` (or `Fixes #N` /
   `Resolves #N`) when the PR fully resolves the issue — these auto-close it
   on merge. Use `Refs #N` only when the PR is a partial step and the issue
   should stay open. Picking `Refs` for a PR that *does* fully resolve the
   issue leaves the issue open after merge and requires a manual close —
   bitten on v1.1's #47/#49/#50.
2. Run the multi-agent review. The canonical entry point is **user-triggered
   `/ultrareview`** (cloud, billed — Claude cannot launch it itself). The
   Claude-invokable local equivalent is the `pr-review-toolkit:review-pr`
   skill, or dispatch individual `pr-review-toolkit:*` subagents in parallel.
3. Post each finding as an **inline review thread** on the diff (not a single
   summary comment) so each one can be resolved independently. The `pr-review`
   skill at `.claude/skills/pr-review/` is the canonical end-to-end recipe
   for this whole workflow — it wraps `pr-review-toolkit:review-pr` from
   step 2 and covers posting, fixing, resolving, and hand-off. For this step
   specifically it batches findings into a single pending review via the
   GitHub MCP's `pull_request_review_write`. The older `post-finding` skill
   at `.claude/skills/post-finding/` is a `gh api`-based fallback for sessions
   without the GitHub MCP installed.
4. Fix all findings on the same branch.
5. After each fix lands, **resolve the corresponding inline thread** via
   `pull_request_review_write method=resolve_thread` (the MCP handles the
   resolve call; thread IDs are still discovered via GraphQL — see the
   `pr-review` skill §3d). Fallback when the GitHub MCP isn't available:
   the GraphQL `resolveReviewThread` mutation called from Python `subprocess`
   (`gh api graphql` mangles `!` even inside quoted heredocs).
6. Only then declare ready-to-merge.

### Subagent & worktree hygiene

When dispatching subagents into git worktrees for parallel work:

- **Pass the absolute worktree path** in the agent prompt, not a relative one.
  A subagent's cwd is the worktree root, but relative paths in the prompt are
  resolved against the parent's cwd and have caused re-dispatch in past
  Sprint-style sessions.
- **The agent verifies `pwd` and `git branch --show-current`** match the
  expected worktree before touching files. Cheap insurance against the agent
  landing in the wrong tree.
- **Stage by name, never `git add -A`** inside a subagent. A subagent commit
  that swept up unrelated working-tree changes has happened before and needs
  a soft-reset to recover; explicit `git add <file> <file>` makes the commit
  scope auditable from the prompt alone.

These extend (don't duplicate) the global `~/.claude/CLAUDE.md` rules on
`git -C` vs bare `git` inside worktrees.

### Hooks (repo-specific notes)

The global `~/.claude/CLAUDE.md` already forbids skipping hooks and
force-pushing — those rules are not restated here. Repo-specific:

- The pre-commit / pre-push hooks gate on **detekt + secret scanning**; a
  hook failure means real signal, fix the underlying issue.
- `.claude/hooks/block-dangerous-bash.sh` **pattern-matches the full
  command-line text**, not just argv. Consequence: a forbidden flag name
  appearing inside a `git commit -m "..."` body (even as documentation) is
  also blocked. If you need to mention one of the forbidden flags in commit
  copy, rephrase ("skip hooks", "force-push") instead of using the literal
  flag. To *author* text containing a blocked literal (test fixtures, docs),
  use the **Write/Edit tools** — the hook intercepts Bash only. Its matcher is
  deliberately **wide**, and matches a *union* of normalizations (quotes,
  backslashes, `$x`, `${x-word}`, `$'\x6d'`, brace lists, line continuations)
  because a single lossy rewrite can *destroy* a match — that bug let
  `merge$x` through once. Consequence, hit repeatedly: a `git commit -m "…"`
  whose message merely *mentions* the merge command is blocked. Write the
  message to a file with the **Write tool** and use `git commit -F <file>` —
  that command text is clean.
- `.claude/hooks/block-lockfile-edits.sh` rejects Edit/Write on
  `app/gradle.lockfile` (fail-closed) — regenerate it with `--write-locks`.
- `.claude/hooks/block-gradle-wrapper-pin.sh` rejects `./gradlew wrapper`
  without `--gradle-distribution-sha256-sum`, which would drop the SHA pin.

### Project skills & agents

- Skills (`.claude/skills/`): `pr-review`, `post-finding` (see PR review),
  `release` (cut a release — wraps SHIPPING.md §B), `verify-mermaid`,
  `milestone-start`, `wrap`.
- Review agents (`.claude/agents/`): `compose-ui-reviewer` (ui/ changes),
  `kotlin-coroutines-reviewer` (coroutine/ViewModel code),
  `android-test-environment-reviewer` (`app/src/test/` changes).

### detekt config: list keys REPLACE, not merge

[`detekt-config.yml`](detekt-config.yml) overrides specific rules on top of
the bundled defaults. When you override a **list-valued** field (`excludes`,
`ignoreNumbers`, `comments`, `ignoreAnnotated`, ...), Detekt **replaces** the
default list instead of merging into it. Concrete consequence: if you add one
new excluded path to `MagicNumber.excludes`, you must also re-list every
default exclusion (`**/test/**`, `**/androidTest/**`, `**/*.kts`, ...) or the
rule silently starts firing on test paths it was never meant to police.

The existing `MagicNumber.excludes` block already mirrors the default list —
follow that pattern when adding new list overrides.

### Release signing config

Release builds read four Gradle properties from `~/.gradle/gradle.properties`
(or CI env vars). The keystore lives outside the repo:

```
PANTRY_TRACKER_RELEASE_STORE_FILE       # absolute path; no ~ expansion
PANTRY_TRACKER_RELEASE_STORE_PASSWORD
PANTRY_TRACKER_RELEASE_KEY_ALIAS
PANTRY_TRACKER_RELEASE_KEY_PASSWORD
```

Three valid configurations, enforced by [`app/build.gradle.kts`](app/build.gradle.kts):

| State | `assembleRelease` produces |
|---|---|
| All four set | `app-release.apk` — signed, installable |
| None set | `app-release-unsigned.apk` — *not* installable; build-size only |
| Some-but-not-all | `GradleException` at configuration time, naming the missing props |

`STORE_FILE` must be an absolute path — Gradle's `file()` does not expand `~`,
and a typo'd path fails at configuration time (not during
`validateSigningRelease`).

Full one-time setup: [`docs/release/SHIPPING.md`](docs/release/SHIPPING.md) §B.

### Release process

See [`docs/release/SHIPPING.md`](docs/release/SHIPPING.md); the `release`
skill drives it. The v1 path is section B (sideload of release APK). Two
non-obvious bits:

- **Dependency lockfile**: `app/gradle.lockfile` is **tracked on `develop`**
  per Gradle's "lockfiles should be checked in to source control" guidance;
  Dependabot keeps it current alongside `gradle/libs.versions.toml`. At a
  release tag, `--write-locks` runs once more and commits the diff (if any)
  in a dedicated `chore(release): lock dependencies` commit for post-hoc
  CVE forensics. See [`docs/release/SHIPPING.md`](docs/release/SHIPPING.md)
  §"Release-tag dependency-lock procedure" and the "Things that have bitten"
  lesson on lockfile tracking below for the full reasoning.
- **Gradle wrapper upgrades**: `./gradlew wrapper --gradle-version X.Y.Z`
  alone drops `distributionSha256Sum`. Use the atomic two-flag form documented
  in SHIPPING.md "Note: `distributionSha256Sum` must move atomically …".
  `.github/workflows/ci.yml` asserts the pin on every PR.

## Layout

```
detekt-rules/                   # pure-JVM module: custom detekt rules (ErrorTone)
  src/main/kotlin/.../detekt/   # ErrorToneRule + PantryRuleSetProvider
  src/test/kotlin/.../detekt/   # ErrorToneRuleTest — proof the rule fires
app/                            # the Android :app module
  src/main/java/de/docgerdsoft/pantrytracker/
    data/local/                 # Room entities, DAOs, AppDatabase
    data/remote/                # Ktor client for Open Food Facts (OffApiClient)
    di/                         # AppContainer — manual constructor wiring (no Hilt in v1)
    repository/                 # ProductRepository — wraps DAO + OFF fallback
    ui/                         # Compose screens (home, scan, detail, buylist), common/ widgets + theme
    util/                       # small cross-cutting helpers
    MainActivity.kt, PantryTrackerApp.kt, PantryTrackerNavGraph.kt
docs/
  adr/                          # Architecture Decision Records (backfill track)
  architecture/                 # arc42 — load-bearing for design-decision context
  brand/, images/               # brand assets (hero.svg) + README screenshots
  release/SHIPPING.md           # release procedure + gotchas
  security/                     # dated security review notes (e.g. 2026-05-17)
  security-posture.md           # supply-chain / accept-risk posture
  superpowers/specs/            # design specs incl. v1 kitchen-inventory-design.md
  superpowers/plans/            # dated implementation plans
  uat/                          # UAT checklist used for v1 sign-off
scripts/uat/                    # Claude-runnable emulator UAT automation (+ README)
CHANGELOG.md                    # release notes, terse-by-policy
SECURITY.md                     # disclosure policy — see below
```

## Security

Reporting policy lives in [`SECURITY.md`](SECURITY.md). For findings raised
during development, the backlog and accept-risk decisions live in tracked
GitHub issues (search label `security`). Dated security-review documents land
under `docs/security/`.

## Things that have bitten past sessions

*Eviction criterion: remove an entry when one of these is true — the
underlying library version that caused it is no longer in
`app/gradle.lockfile`; the convention has been encoded as a detekt / lint
rule; the CI workflow, pre-commit hook, or build script that surfaced it
now catches the problem; or the workflow doc the entry mirrors has been
restructured to make the lesson load-bearing on its own.*

- **`runCatching` swallows `CancellationException`**. In `suspend` code use a
  plain `try/catch` and rethrow `CancellationException` explicitly — otherwise
  a cancelled `viewModelScope` job can still race a state write into a
  successful-looking flow.
- **Compose `androidTest` asserts**: bare `assert()` is a no-op on ART, so a
  failing assertion silently passes. Use `org.junit.Assert.*`
  (`assertEquals`, `assertTrue`, ...) or the Compose test-rule assertions
  (`assertExists()`, `assertIsDisplayed()`). `assertDoesNotExist()` is a
  member function on `SemanticsNodeInteraction`, not an extension — no
  import needed.
- **Control characters in Kotlin test source**: write them as `\uXXXX` escapes
  (six visible source characters), not literal control bytes. Tooling that
  reads the file otherwise faithfully writes whatever byte landed there.
- **Real-device UAT is non-negotiable for HTTP-client changes.** JVM tests
  with `MockEngine` cannot reproduce CDN-specific behaviour like chunked
  transfer encoding (OFF chunks everything and omits `Content-Length`). A
  header-keyed policy that all unit tests endorse can still brick every
  scan on a real device. Anything that touches request/response headers,
  body validation, or response classification needs a real-device smoke
  test before merging — see `docs/uat/v1-uat-checklist.md`.
- **Instrumented-test regressions need an emulator, not review.** Bugs that
  don't reproduce in JVM tests (e.g. the permission-revoke crash below) are
  invisible to static analysis and PR review: run
  `:app:connectedDebugAndroidTest` locally or let CI's emulator job run.
- **Release-procedure gotchas** (`GRADLE_USER_HOME` redirect masking signing
  props; `gh release create` returning a spurious `422 ReleaseAsset.name
  already exists` after a successful upload) are documented in
  [`docs/release/SHIPPING.md`](docs/release/SHIPPING.md) "Common gotchas" —
  consult that table before debugging a release-build or release-publish
  failure.
- **User-facing error messages must start with `"Couldn't <verb>: ..."`** —
  not "Could not", "Error:", or a raw exception string; the reason is
  typically `e.message ?: "unknown error"`, never a stack trace.
  `ErrorToneRule` (`:detekt-rules`, wired via `detektPlugins`) enforces it
  PSI-only: any literal in the error-only `ScanUiState.Phase.Error(...)`, and
  only recognised wrong-tone openers in shared sinks (`showSnackbar`, `Toast`)
  so success copy passes. **Blind spots** (human responsibility): messages
  passed as a `val` (e.g. `DetailViewModel` → `DetailScreen`), concatenation,
  `getString` lookups, interpolation-first templates. When touching the rule:
  detekt **silently swallows** rule exceptions (BUILD SUCCESSFUL, zero
  findings — use `debug = true`), a stale daemon can pin the old rule jar
  (`./gradlew --stop`), and `:detekt-rules:test` (`ErrorToneRuleTest`) is the
  regression guard. Custom rules compiled into the app test source set are
  silently inert — keep them in the standalone module. Eviction criterion:
  `ErrorToneRuleTest` is deleted or `pantry.ErrorTone` leaves
  `detekt-config.yml`.
- **Before changing a UAT script or filtering an instrumented test**, follow
  [`scripts/uat/README.md`](scripts/uat/README.md) §"Before-PR end-to-end
  checklist" — a non-interactive fresh-shell run is required; static gates
  don't catch its footguns. Eviction criterion: that section is deleted.
- **Revoking a HELD runtime permission kills the shared `androidTest` process.**
  Signature: the in-flight test reports as FAILED, then the run aborts with no
  logcat for the crashed pid (`ActivityManager: Killing <pid>: permissions
  revoked`). Mitigation: never call `revokeRuntimePermission` on a held
  permission in a shared instrumentation process — use a test seam (see
  `CameraPermissionGate.isCameraGranted` for the pattern); for tests that pin
  state another way, just delete the revoke. Source: issue #117.
- **Custom `AndroidJUnitRunner.newApplication()` is the reliable Application
  swap for `androidTest`** — the androidTest manifest's `android:name` loses,
  because the Application class comes from the *target* manifest. See
  `PantryTestRunner.newApplication`. The swap is global, so the test
  Application must call `super.onCreate()` and stay transparent unless a test
  opts in.
- **Keep `app/gradle.lockfile` tracked on `develop`** (Gradle's guidance;
  Dependabot updates it with `libs.versions.toml` now that dependabot-core
  #12557 is fixed). Do **not** reintroduce `git rm --cached
  app/gradle.lockfile`. If a Dependabot PR bumps only `libs.versions.toml`,
  regenerate with `./gradlew :app:dependencies --write-locks` and amend the PR.
- **GitFlow ruleset constraints.** Keep `develop` the default branch —
  `Closes #N` only auto-closes on merges to the default branch. Rulesets:
  **16948699 "Protect main"** (strict up-to-date required) and **16993554
  "Protect develop"** (strict not required, avoiding rebase churn). Keep
  `required_linear_history` *off* on both: `release/<version>` → `main`
  merges are non-fast-forward by construction.
- **CodeQL Kotlin extraction needs three build flags at once** — Kotlin
  compiler in-process, build cache off (`clean` + `--no-build-cache`), and
  trace mode (not `build-mode: none`, which is Java-only). Each failure gives
  the same "no source code seen during build" error, so a green Gradle build
  under the tracer proves nothing — watch the `Analyze (java-kotlin)` check.
  The build-step comment in [`codeql.yml`](.github/workflows/codeql.yml)
  documents why. Eviction criterion: codeql.yml is removed, or CodeQL ships
  source-only Kotlin extraction.
- **Scorecard scores aren't proportional — read
  [the per-check docs](https://github.com/ossf/scorecard/blob/main/docs/checks.md)
  before predicting.** Branch-Protection is tiered (a solo maintainer is
  capped at Tier 1 = 3/10); Fuzzing recognises only a whitelist, and
  **Jazzer is not on it**.
- **`.kts` + `java.time.Duration` inside a Gradle DSL block needs an explicit
  import** — `java.time.Duration.ofMinutes(N)` fails with `Unresolved
  reference 'time'` because Gradle's `java { }` extension shadows the `java`
  package root. Use `import java.time.Duration` + bare `Duration`; import
  other `java.*` roots explicitly too.
- **Robolectric tests add 0% to the on-the-fly JaCoCo report** — the sandbox
  classloader reloads un-instrumented bytes. Only plain-JVM tests move the
  JVM-only number; the coverage that clears the 0.80 LINE gate comes from the
  emulator `androidTest` `.ec` (figures: comments in `app/build.gradle.kts`).
  Do NOT run `:app:jacocoTestCoverageVerification` off-emulator — it fails by
  design. Crediting Robolectric lines needs JaCoCo offline instrumentation (a
  maintainer decision). Eviction criterion: the build switches to offline
  instrumentation.
- **Screenshot goldens are host-non-portable — regenerate them through CI,
  and CI only runs on PRs.** The `@GraphicsMode(NATIVE)` goldens in
  `app/src/test/snapshots/` are byte-exact; never commit dev-box renders.
  Procedure (also in that dir's README): delete the stale goldens → push
  with the PR open → the `build` job fails and uploads
  `screenshot-goldens-actual` → `gh run download <id> -n
  screenshot-goldens-actual` → eyeball each PNG → commit. Never `@Ignore`
  instead of regenerating. Scope it both ways: a theme change stales every
  themed golden that renders the changed role, and *only* those — grep the
  screenshot-test sources for the changed `colorScheme.<role>` plus
  `Surface(`/`Card(`/`tonalElevation` first; no match, no regen. Icon goldens
  stale only on an icon-asset change. Eviction criterion: the
  `upload-artifact` step leaves `ci.yml`.
- **Reading string resources in a Compose coroutine trips the
  `LocalContextGetResourceValueCall` lint** (error severity) — e.g.
  `LocalContext.current.getString(...)` inside a `LaunchedEffect { collect
  { … } }`. Fix: resolve the *templates* with `stringResource()` in
  composition, then `String.format(Locale.getDefault(), template, arg)` in
  the coroutine (bare `.format()` trips detekt's `ImplicitDefaultLocale`).
  A `Context` passed as a function parameter is not flagged — the other
  escape. Eviction criterion: the lint is downgraded or removed.
- **A stale local Gradle cache can fail at an *earlier* task than CI** (e.g.
  a KSP `EOFException`), masking the real failure — `./gradlew clean` before
  trusting a local CI reproduction's failure point.
- **`codecov/project` never posts here (account-level Codecov fault, #228
  won't-fix) — the required coverage gate is the emulator `androidTest` job**
  on the develop ruleset. Don't re-investigate; the evidence is in #228.
  General lesson: never promote a check to **required** until you've *seen*
  it post green on a real PR — one that never posts deadlocks every merge.
  Eviction criterion: `codecov.yml` is removed, or `codecov/project` starts
  posting.
- **Mermaid: `off`/`on` are reserved participant ids (case-insensitive).**
  `participant OFF` breaks the whole diagram on GitHub; use
  `participant OFFApi as Open Food Facts`. Message text after `:` is
  freeform, but `stateDiagram-v2` transition labels reject unquoted `()` and
  literal `"`. Run the `verify-mermaid` skill before pushing, then still
  eyeball the rendered PR — review agents' grammar-reasoning verdicts have
  been wrong. External renderers (kroki/mermaid.ink) are blocked as exfil.
  Eviction criterion: a Mermaid renderer runs in CI, or the repo stops
  embedding Mermaid.
- **`manifest_path` on a Dependabot alert from Automatic Dependency Submission
  is an information-free label, not a classpath hint** (always
  `settings.gradle.kts`). Find the real source with `./gradlew
  :app:dependencies` / `./gradlew buildEnvironment`. **Three levers:** (1)
  `:app` configs → `resolutionStrategy.eachDependency` in
  `app/build.gradle.kts`; (2) the root buildscript/plugin classpath →
  `buildscript { configurations.classpath { resolutionStrategy.force(…) } }`
  in `build.gradle.kts` — this IS forceable, contrary to the netty section of
  `docs/security-posture.md` (fix tracked in #294); (3) genuinely blocked →
  accept-risk (e.g. KGP, #292: the force leaks a prerelease `kotlin-stdlib`
  and breaks locking). **A pin expires** when new advisories move the
  vulnerable range (#290): re-derive the current first-patched version
  rather than trusting the alert's `first_patched_version`. Dependabot can
  never open a PR for this alert class — don't wait for one. Eviction
  criterion: Automatic Dependency Submission reports real per-classpath
  manifest paths.
- **Never let parsed shell text decide an ALLOW — parse only to deny, and put
  carve-outs at the typed tool layer.** Recognising a merge in a Bash string
  means re-implementing bash expansion; three adversarial rounds on
  `block-dangerous-bash.sh` each introduced a new defect and never converged
  (#297/#298/#300). Hence all shell merges are refused and the carve-out lives
  in the GitHub MCP tool. Before adding any guard: if the policy needs facts
  not in argv (author, base branch, merge state) or the input is
  attacker-chosen text, check where the values arrive typed. The hook is a
  speed bump — a matcher miss is a total bypass (it ends in `exit 0`); the
  governance rule above is the binding control. Eviction criterion: the hook
  stops pattern-matching command text.
