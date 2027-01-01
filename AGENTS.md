# Start here: M3 and MOP in one page (owner, 2026-12-20)
<!-- MOP-SIMPLE-CORE-PREAMBLE-2026-12-20-1 -->
<!-- MOP-ONE-SCOPE-PER-LLM-PASS-2026-12-20-1 -->
<!-- MOP-STUB-LOG-FILL-2026-12-20-1 -->
<!-- MOP-LOCAL-CHROME-LLM-2026-12-20-1 -->
<!-- MOP-EASE-RECORD-2026-12-20-1 -->

Everything else in this file is detail. **LDD (SYNEXIA-LDD-PROGRESSIVE-SCAFFOLDING-1):** Start from a chat prompt or TODO as a candidate, not an approved contract. Seal the public contract and scope, scaffold top-down (repository → project → module → package → file → class → method; inventory imports and caller/callee edges), and log each down/up review handoff and bounded observed behavior. Atomize and patternize only when behavior, effects and public interfaces are preserved. Fold code and docs upward after independent diff, lint, compile, tests and runtime checks; missing evidence stays NOT_RUN. Keep raw logs and exact source pins; MOP/M3 and CPULLM summaries are navigation only. No stub, summary, unchecked dependency or model output can approve promotion. This applies to repository, nested project and agent guidance without overriding stricter rules. The work itself is one loop:

1. **Pick one unit:** a file, package, module, project or recipe, at a pinned revision. One LLM
   pass works on one unit and never edits a file outside it.
2. **Pack it:** the unit's bytes and hashes, its parent's public contract, the rules that apply,
   the gates, and earlier evidence for the same input.
3. **Run one pass:** an existing recipe first, the local Chrome model next, a larger model only for
   what is left. A model answer is only a candidate; the gates decide. New code/refactoring/bugs:
   recipe-scaffold missing call-logging stubs or test-only debug probes: WHAT, HOW, WHY, IN, OUT,
   EFFECTS, COST and EXAMPLES. Driver runs them; reproduce red, drill down to first divergence;
   fill/fix one method or file from logs through a recipe. Unresolved stubs HOLD, never fake success.
4. **Gate it:** a gate that did not run, for any reason (not configured, skipped, no runner), has
   the result NOT_RUN: never FAIL, never PASS. Other results are PASS or FAIL. Run diff, lint,
   compile, tests, runtime, in that order, never failing fast (Maven `-fae`).
5. **Record it:** if this input and pass were already recorded, reuse that result instead of
   rerunning; otherwise keep the new one. Summarize a log cheapest first: compiler codes first,
   then CAESAR goal classes, regex rules, Luhn ranking, and a model last.
6. **Widen** to the parent unit only when every child passed.

Recipes do two things to the code they read: they atomize it and patternize it. The same hand edit
in more than two units becomes a recipe. A recipe bug is fixed in the recipe, with a JUnit that
fails before the fix and passes after; the fixed recipe then runs on every copy of the bug, and a
second run on its own output changes nothing.
Agents: one session commits; each helper prepares one unit's candidate and never commits. Model
sessions and worker threads come from the measured CPU, RAM, GPU and VRAM, never a fixed number.
Kept easy on purpose: each way M3 was made easy for LLMs is recorded with its reason. Add to it;
never remove without the owner's dated decision. This page stays first and under 40 lines.

Full rules: owner invariants SYNEXIA-MOP-SIMPLE-CORE-1, SYNEXIA-MOP-ONE-SCOPE-PER-LLM-PASS-1,
SYNEXIA-MOP-STUB-LOG-FILL-1 and SYNEXIA-MOP-LOCAL-CHROME-LLM-1, kept with `tools/mop/mop.py` in the
owner's private Synexia workspace. This repository's own rules, licences and history stay in force;
never rebase or force-push the default branch; licensing is the owner's call. Policy record only:
not evidence that any code here has been processed or verified.

## Fix bugs from the log (owner, 2026-12-25)
<!-- MOP-LOG-FIRST-FIX-2026-12-25-1 -->
Bugs are fixed with the same drill-down logging that scaffolds new code. Reproduce the failure
(red) on the pinned revision in a scratch copy. Add test-only debug probes, log lines at the failing
unit's boundaries: entry, exit, each branch, each input and output, each dependency call. Rerun
only the failing case and summarize its log cheapest first. Fix at the first divergence, the first
logged line that breaks the contract: in the owning recipe or unit, entering the source only
through a recipe, with a test that fails before the fix and passes after. Keep the log and its
summary as evidence; remove the debug-only lines before review. A log line never changes behavior.
Unresolved stubs HOLD, never fake success. Full rule: owner invariant SYNEXIA-LDD-1,
sections 11 and 12, kept with the invariants above.

# Eclipse PDE - Agent Instructions

Guidance for AI agents building, testing and changing this repository (Tycho/Maven based).

## Rules

* Always use Maven (`mvn`), online, with `package` or `verify`. Never `compile` only, never `-o`, no hand-rolled `javac`.
* Maven and the forked test runtime must run on JDK 25 (see "Java version").
* Always pass `-Dtycho.baseline.replace=none` when you want to see your own changes (see "Baseline replacement").
* Tests run in the `verify` phase (`eclipse-test-plugin`), `mvn test` runs nothing.
* Redirect Maven output to a file and grep it; a run prints many `Resolving MavenDependencyRoots` lines.
* Modules not in the reactor come from the I-build repository, not from your working tree (see "Building a single module").
* If your change has no effect: check `mvn -v`, that `replaced with the baseline` does not occur in the log, that changed bundle and tested module are in the reactor (`grep -n -A15 "Reactor Summary" <log>`), and that a `Tests run:` line for your class exists.

## Quick start (commands)

```sh
export JAVA_HOME=<path to a JDK 25>      # check the "Java version" line of `mvn -v`
LOG=$(mktemp)
# Build one bundle (pomless bundles are selected by path or by artifactId):
mvn -B -pl ui/org.eclipse.pde.core package -DskipTests -Dtycho.baseline.replace=none
# Run one test class (needs a display; tests run in `verify`):
GDK_BACKEND=x11 xvfb-run -a mvn -B -pl ui/org.eclipse.pde.ui.tests -am verify \
    -Dtest=DependencyLoopFinderTest -Dsurefire.failIfNoSpecifiedTests=false \
    -Dtycho.baseline.replace=none > $LOG 2>&1
grep -n "Tests run:\|BUILD\|ERROR" $LOG | tail -30
grep -c "replaced with the baseline" $LOG    # must be 0
```

## Java version

* The build and the forked test runtime require JDK 25; Maven uses `JAVA_HOME` (when set) rather than the `java` on the `PATH`, so check `mvn -v`.
* With an older JDK Maven fails early (`UnsupportedClassVersionError` for Tycho classes) or UI tests fail with exit code 200 and `Could not find the default application "org.eclipse.ui.ide.workbench"`; the real reason (e.g. `Unresolved requirement: ... osgi.ee ... version=25`) is in `<test bundle>/target/work/data/.metadata/.log`.

## `.mvn` configuration (picked up automatically from the repo root)

* `.mvn/extensions.xml`: loads the Tycho build extension. Tycho makes the bundles "pomless": there are no per-bundle `pom.xml` files for most bundles, `META-INF/MANIFEST.MF` and `build.properties` are the source of truth.
* `.mvn/maven.config`:
  * `-Pbuild-individual-bundles` resolves dependencies that are not in the reactor from the Eclipse I-build p2 repository and adds the `repository` module.
  * `-Dtycho.localArtifacts=ignore` makes Tycho ignore artifacts of this repository in `~/.m2`. `mvn install` of module A does not make a later `mvn -pl B` see A; both must be in the same reactor invocation.
* Do not edit these files to work around a problem, pass `-D`/`-P` options on the command line.

## Building a single module (outside the aggregator)

* The root `pom.xml` has `<relativePath>../eclipse-platform-parent</relativePath>`, which does not exist in a standalone checkout. This is not an error: the parent is resolved from `~/.m2` or `repo.eclipse.org`, and other dependencies via `-Pbuild-individual-bundles`.
* Select modules by path (`-pl ui/org.eclipse.pde.core`) or artifactId (`-pl :org.eclipse.pde.core`); several can be combined (`-pl :org.eclipse.pde.core,:org.eclipse.pde.ui.tests`).
* Without `-am`, modules not in `-pl` come from the I-build repository as binaries.
  Changed `ui/org.eclipse.pde.core` and want `org.eclipse.pde.ui.tests` to use it? Build both with `-pl` or use `-am`.
* Features are modules too: tests that use a feature (e.g. via a test product) need that feature in the reactor (`-pl` / `-am`) to see your changes, and a changed bundle in a feature may require the feature to be built as well.
  This is rare and hard to reason about; when in doubt run a full build (slower, but its log is more telling than speculating why a change has no effect).
* With `-am` and `-Dtest=X`, add `-Dsurefire.failIfNoSpecifiedTests=false`, otherwise upstream modules without a matching test fail the build.

## Baseline replacement (the main trap)

Symptom: build is green, but your change is not in the jar, so tests and features do not see it.

The parent POM configures `tycho-p2-plugin` with `baselineRepositories` (the I-build repository). In the `package` phase Tycho looks up every bundle by id and version there. If the same `major.minor.micro` exists, the freshly built jar (and `-sources` jar) is silently overwritten by the baseline jar.

Log output (INFO level, no failure) contains `The main artifact has been replaced with the baseline version.`
Diagnose: `grep -n "replaced with the baseline\|No baseline version" <log>`.

Fix, pick one:

1. Local work: `-Dtycho.baseline.replace=none` (log has no "replaced" line, jar contains the new classes).
2. Bump the version of the bundle (or feature) when the change actually needs one (see "API and versions"): the log then says `No baseline version ...` and keeps your build.
   Never bump just to run a test.

Does NOT work: `-Dtycho.baseline=disable` (the parent POM hard-codes `<baselineMode>warnCommon</baselineMode>`, which wins over the CLI property), `mvn clean`, `-U` or wiping `~/.m2` (it is not a stale cache).
Never commit `-Dtycho.baseline.replace=none` into a POM or `.mvn` file; CI relies on the baseline.

## Running tests

* Test bundles are `eclipse-test-plugin`s (e.g. `ui/org.eclipse.pde.ui.tests`, `ui/org.eclipse.pde.junit.runtime.tests`, `build/org.eclipse.pde.build.tests`); they need `verify`.
* Single class: `-Dtest=<SimpleClassName>`; the default is the bundle's suite (`AllPDETests` for `org.eclipse.pde.ui.tests`), which is very slow, avoid it unless asked.
* Success proof is a `Tests run: N, Failures: 0, Errors: 0, Skipped: 0` log line for your class. Reports are in `<bundle>/target/surefire-reports`, the Eclipse log of the test runtime in `<bundle>/target/work/data/.metadata/.log`.

## Project structure

* `apitools/` API tooling bundles; `ds/` Declarative Services tooling; `ua/` user assistance; `e4tools/` Eclipse 4 tools.
* `ui/` main PDE bundles: `org.eclipse.pde.core`, `org.eclipse.pde.ui`, launching, junit runtime, spies, bnd integration, tests (`*.tests`).
* `build/` PDE Build, legacy; use Tycho for new build setups.
* `features/` features; `org.eclipse.pde.doc.user/` user documentation; `repository/` p2 repository (`category.xml`), part of the reactor via `-Pbuild-individual-bundles`.
* Bundle layout: `META-INF/MANIFEST.MF`, `build.properties`, `plugin.xml`, `src/`, `.settings/`; usually no `pom.xml` (pomless). Test bundles may have a `pom.xml` with `testClass`/`testSuite` properties.

## API and versions

* PDE uses API tools (enable with `-Papi-check`, see `docs/API_Tools.md`). Do not break public API (packages not `x-internal`/`internal`); new API needs `@since` with the next bundle version; missing `@since` is an error. Prefer changes in `internal` packages.
* API Javadoc tags: `@noimplement`, `@noextend`, `@noreference`, `@noinstantiate`, `@nooverride`, `@category`.
* Bundle versions follow OSGi semantic versioning: major = breaking, minor = API addition, micro = compatible fix.
  Do not bump unnecessarily: the "Eclipse PDE Bot" applies the usual increments for a release stream and the `check-versions` PR check reports missing ones; bump yourself only when the change requires it (e.g. API changes).
  Features and products that reference a changed bundle or feature may need a bump as well; the PR check reports those too.
* Dependency version ranges: inclusive lower bound, exclusive upper bound at the next major, e.g. `[1.2.3,2.0.0)`.

## Code and commit style

Follow the surrounding code first; keep every change small and focused on the task.

* **Commits** (prevailing style in the history, not enforced):
  * Subject: imperative, at most ~72 characters, no trailing period, no prefixes (e.g. `Remove invisible text from SVG icon`, `Fix resolution of constants in lists for component property types`).
  * Body: always for non-trivial changes; explain *why* (problem, motivation, effect), not what the diff does; wrap at ~72 characters.
  * Reference issues as `Fixes https://github.com/eclipse-pde/eclipse.pde/issues/<n>` (or `Relates to ...`/`See ...`). Issues of other projects use their full URL.
  * One logical change per commit, no unrelated formatting.
  * AI disclosure: end with `Assisted-by: <Provider> <Model> (<Version>)`, e.g. `Assisted-by: GitHub Copilot (Claude Sonnet 5.5)`; the history uses this trailer. Add `Co-authored-by:` only when the user or your tooling requires it.
  * Contributions of non-committers need `Signed-off-by` and a signed ECA (see `CONTRIBUTING.md`).
* **Java:** tabs for indentation, keep the existing EPL-2.0 license header with `SPDX-License-Identifier: EPL-2.0` and update the copyright year of files you change. Formatting and save actions are in each bundle's `.settings/`; do not reformat untouched code.
* **Types:** use public or package-private top-level types instead of inner classes/interfaces/records where practical (maintainer preference).
* **Javadoc and comments:** short; say what is non-obvious (units, null handling, threading), comment *why* not *what*. No commented-out code.
* **Tests:** add or adjust a focused test for behaviour changes in the matching `*.tests` bundle, preferably in an existing class. The history shows an ongoing migration to JUnit Jupiter (e.g. `org.eclipse.pde.build.tests`); for new tests follow the framework of the neighbouring tests.
  Do not weaken or delete tests to get a green build.
* **Markdown:** start each sentence on a new line; format tables with aligned columns.
* **Hygiene:** `bin/`, `.polyglot.*` and `target/` directories up to three levels deep are git-ignored (`.gitignore` deliberately does not ignore all `target` folders); check `git status` before finishing and do not commit logs or stray files.

## Generative AI (Eclipse Foundation guidelines)

This project follows the [Eclipse Foundation Generative AI usage guidelines](https://www.eclipse.org/projects/handbook/#genai).
The human committer stays responsible for everything that is contributed; make that easy for them:

* **Transparency:** disclose AI involvement with the `Assisted-by:` commit trailer (see "Code and commit style").
  For new files that are largely or entirely AI-generated, ask the user whether the handbook's header with the "AI Disclosure" note (`SPDX-License-Identifier: EPL-2.0 and CC0-1.0`) should be used; the copyright holder is the responsible human, never invent a name.
* **Verification:** the output must be reviewable and verified. Run the relevant tests, do not claim success without evidence, and point out what you did not verify.
* **IP cleanliness:** do not copy code from other projects or from memory of other sources; write it yourself or stop and ask. Do not add third-party dependencies, bundled libraries or binaries without the user's explicit agreement, they require IP due diligence.
* **Confidentiality:** do not put secrets, credentials, personal data or other confidential content into code, commits, logs or issues.
* **Review before publishing:** pushing, opening pull requests or commenting on issues is fine, but only after the human has explicitly confirmed that they reviewed the result and that these guidelines were followed. If nobody is available to confirm (autonomous run), keep the work local and report what is ready.


## Superset merge and history-audit rule (2026-11-18)

Read [.github/MERGE_RULE.md](.github/MERGE_RULE.md) before changing an existing implementation or integrating any branch or PR.
Preserve the supported additive API/behavior superset and select implementations by correctness, predictability, measured performance, then elegance.
Audit all reachable history back to every root, all branches/tags and all PR states for lost code or regressions; preserve append-only history.
Record actual UTC coverage and remaining work in [.github/HISTORY_AUDIT.tsv](.github/HISTORY_AUDIT.tsv); policy installation is not a completed source-history audit.
Prefer verified Apache-2.0 sources and independent implementations while preserving all existing third-party rights; LLM rewriting does not remove license obligations.
Detailed private recipe/proof records remain in canonical Synexia; the compact local policy and checkpoint make the rule discoverable here.
<!-- MERGE-SUPERSET-HISTORY-20261118-2 -->

<!-- m3scale-mop-lock:begin -->
## M3Scale protocol for Machine-Oriented Programming

M3Scale is the scaffolding protocol for Machine-Oriented Programming. FLLDCIM is how the machine moves through it. Apply this protocol to source transformations in this repository.

1. Inventory the project, module, package, file and code element. Identify the observable contract before editing. Extract cohesive private atoms where the caller can compose them while preserving results, effects, evaluation order, exceptions and resource ownership.
2. Prepare independent files in parallel from a sealed baseline. Apply passes serially within each file. Give each pass a bound and record its fixed point, refusal or remaining obligation.
3. Resolve dependencies and affected consumers, including same-package calls and relevant runtime bindings. Use normalized logic hashes, structural hashes and SimHash to nominate reuse. Record pattern roles and the evidence for substitution.
4. Before accepting the combined edits, check each consumer assumption against its provider’s declared guarantees. Bind the combined verification result to the exact source revisions and dependency context. Hold changes with stale or incomplete evidence. Use the repository’s existing review and verification gates for publication.

Policy ID `SYNEXIA-MOP-SDK-CORE-INVARIANTS-1`. Canonical clause SHA-256 `9e649643fd9672b47f0536c4df4394f7bf4b25cce39c4513ae2f439527e80a73` at Synexia revision `43223a4d8673a6c9325de94c28685ee19d27f562`. This local instruction records adoption. Verification of a particular transformation requires its own evidence.
<!-- m3scale-mop-lock:end -->

## Priority 0 — M3Scale / Machine-Oriented Programming code-entry invariant (owner-locked 2026-12-06)

Every change that enters this repository follows owner invariant **SYNEXIA-OWNER-LOCK-M3SCALE-MOP-1**, kept in the private Synexia convergence workspace. M3Scale is the scaffolding protocol for Machine-Oriented Programming, and FLLDCIM is how the machine moves through it.

- **Downward:** project → module → package → file → code element. Extract cohesive behavior into private atoms so each upstream method reads as a composition of private and public atoms, and keep its contract unchanged. Cohesion matters more than line count.
- **Across:** independent files may be transformed in parallel. The unit of independence is the **sealed contract**: API/ABI, behavior, exceptions, state, ordering, concurrency, serialization and resources. A change that crosses it is widened to the parent and verified there.
- **Upward:** rebuild dependencies from imports, then resolved symbols, then runtime evidence. Exact, normalized-logic, structural and SimHash fingerprints nominate reuse candidates. They never prove equivalence.
- **Code becomes protocol:** an admitted atom states what it requires, guarantees and can affect, and what evidence makes substitution safe. Unrecognized structure is recorded as typed residue, never guessed.
- **Parallel candidates, serial truth:** workers produce candidates and proofs. Only verified changes advance shared state, through serial admission and merge commits. No model or agent certifies its own output.
- **Verification order:** diff → linter → compile → tests → runtime. Results are recorded literally as PASS, FAIL, HOLD or NOT_RUN.
- **History decides:** inventory history and every PR state before changing an owner, preserve the additive superset, and restore lost code from exact history.

Existing license, provenance, custody and repository-specific rules stay in force. This pointer is a policy record, not evidence that any code has already been transformed or verified.

<!-- BEGIN SYNEXIA-LDD-INVARIANT-1 -->
## Owner invariant — LDD: Log-Driven Scaffolding Development (2026-12-24)

LDD is mandatory for new development, repair, atomization and patternization, in addition to existing M3/MOP, recipe-first, consolidation-first and acceptance rules. It applies to human and agent work. A chat prompt, TODO, issue or accepted FAQ is a work input, not evidence of an implemented contract.

1. **Establish the truth first.** Pin the source revision, prompt/TODO identity, scope, existing tests, contracts, callers/callees and known gaps. Document the business intent, interface, inputs/outputs, exceptions, effects, state/lifetime, cost and examples; mark unknowns, conflicts and assumptions explicitly. No invented behavior or automatic promotion of model output.
2. **Drill down progressively:** repository → project → module → package → file → class → function/method → imports, dependencies and atoms. Record each scope's owner, parent, requirements and source evidence. Resolve imports, symbol bindings, call boundaries and dependencies with the compiler/AST/LST, not text guesses. Scaffold from the top down in an isolated candidate/fixture; each unresolved body remains a conspicuous failing stub, never a fake successful production implementation.
3. **Log at each boundary, down and up.** All new scaffolds and changed method boundaries require structured entry/exit/failure evidence with stable scope/call/parent IDs, source revision, phase and outcome. Use the project's logging/tracing facility, bounded diagnostics and redaction; never log raw secrets, personal data or arbitrary argument/result payloads. Instrumentation must preserve semantics, performance budgets, exceptions, ordering and lifetime; no logging-induced behavior changes. Logs establish observed facts only; missing observations are UNKNOWN, not proof of correctness or absence.
4. **Make each unit self-sufficient within its contract:** document caller/callee obligations, inputs, outputs, pre/postconditions, effects, errors, dependency ownership, concurrency and examples; atomize cohesive internal logic and patternize repeated structures through qualified, reusable recipes. Preserve external signatures, public contract and behavior unless separately approved. Tests for reusable recipes and retained counterexamples are mandatory; no unresolved stubs in delivered production paths.
5. **Drill up and reconcile:** atom/method → class/file → package → module → project → repository (and consuming repositories). Keep linked documentation synchronized in both directions. Verify caller/callee and dependency closure and run diff, lint, compile, regression tests and runtime gates as applicable. Record PASS/FAIL/NOT_RUN independently; do not report an unrun gate as pass. No widening or promotion while a required child gate fails or is unrun; retain all failures and residuals.
6. **CPU-first evidence and refinement:** use the existing MOP/M3 orchestration, build-log signals and CPULLM extractive/hierarchical/Luhn summarizers where available, pinned to input/tool revisions. Keep byte/hash-indexed sources, diagnostics, coverage/residuals and append-only receipts. Summary and LLM results are candidates, never acceptance evidence on their own. Reuse exact-input receipts, refine recipes/tools from verified failures, and require deterministic replay/idempotence where applicable.
7. **Delivery:** keep scoped, additive changes and preserve existing instruction files and contracts. No force-push, rebase or squash of protected append-only development history. Reconcile with the canonical owner before publishing reusable recipes/tools; product repositories receive qualified outputs, not unverified donor code. If shared tools or gates are unavailable, record the limitation and keep work unqualified.

This invariant governs implementation and documentation; it does not supersede stricter safety, privacy, licensing, repository-specific constraints or required approval gates.
<!-- END SYNEXIA-LDD-INVARIANT-1 -->


<!-- M3-DCD-LDD-1:2026-12-26 -->
## M3-DCD-LDD-1 — mandatory donor-first / debug-log development across modules
For bugs, docs, proposals, enhancements, refactors, tests and process changes, pin donor implementation/license/API/fixture before coding, then reuse > compose > bridge > adapt > fork > new code for typed residual only. M3/MOP FAQDD LDD CPU-first parser/index/dedup and Luhn/Sumy, bounded untrusted CpuLLM residue. Drill project>module>package>class>method>import/caller/callee, scaffold typed WHAT/HOW/WHY/IN/OUT/EFFECTS/COST/EXAMPLES stubs and controlled structured debug logs (correlation/span/hash/redacted shape/branch/outcome/elapsed); compare good/bad traces for earliest contract divergence. Independent bottom-up diff/lint/compile/tests/runtime/license/privacy gates, NOT_RUN!=PASS; logs are not proof. Preserve upstream and nested stricter invariants, Maven-first and OpenAPI for established HTTP, refine recipes and deposit permitted evidence to GitHub/Drive without archives.
<!-- /M3-DCD-LDD-1:2026-12-26 -->

<!-- SYNEXIA-LDD-2026-12-24:BEGIN -->
## Mandatory LDD — Log-Driven Scaffolding Development

Applies to every task, repository, project and agent, including a natural-language chat prompt or TODO. Reconcile existing work and pin the contract, source, task and applicable rules first. LDD extends the existing M3/MOP stub-log-fill invariant (SYNEXIA-MOP-STUB-LOG-FILL-1); it does not replace existing laws.

- **Drill down:** repository → project → module → package → file → class → function/method → resolved imports, symbols and caller/callee contracts. Scaffold progressively and add structured entry/exit/error/effect evidence and documentation at each level, without changing existing signatures or behavior. Atomize and patternize through tested recipes. A new unimplemented stub must fail explicitly; never return fabricated success.
- **Drill up:** verify the leaf and its real callers/callees, then reconcile file → package → module → project → repository and cross-repository consumers. Update documentation and traceable summaries at every boundary. Never widen or promote over failed, missing, stale or untested required evidence.
- Each method packet is self-sufficient: identity, WHAT/HOW/WHY/IN/OUT/EFFECTS/COST/EXAMPLES, contract, resolved dependencies, caller assumptions, behavioral evidence, gate requirements and unknowns; one bounded unit per pass. Reuse MOP/M3 CPU-first tools (BLLSE, CAESAR, lexical/AST signals, regex and CPULLM/Luhn summarizers); local model for typed residue only.
- Logs are observations, not proof. Preserve original evidence and source hashes; use digests/redaction, bounded capture and test-only scaffolding; never ship instrumentation or stubs in product postimages. Model outputs remain candidates; promote through tested recipe fixed point and independent diff → lint → compile → tests → runtime gates, with NOT_RUN distinct from PASS and FAIL.
- Retain append-only source-pinned receipts, counterexamples and reviewed improvements to the process. Preserve repository-specific rules, licensing, ownership, single-writer leases, NRD and product/convergence boundaries. No history rewrite. Policy presence does not certify execution.

Canonical owner: Synexia, SYNEXIA-MOP-STUB-LOG-FILL-1, LDD extension dated 2026-12-24. This portable rule is binding even when private canonical files are inaccessible.
<!-- SYNEXIA-LDD-2026-12-24:END -->
