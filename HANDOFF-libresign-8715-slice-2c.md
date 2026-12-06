# HANDOFF: LibreSign #8715, slice 2c (freeze of the remaining request policies)

Date: 2026-12-04, Behat added 2026-12-05. Nothing was opened, commented on or pushed upstream.

## Result

- **Fix branch:** `paulo-raoni/libresign` `fix/8715-freeze-remaining-policies`.
  - One commit, `07dd69713` ("fix: freeze the remaining request policies once the request is sent").
  - It sits on top of upstream `main` `98fd331b0`.
  - Author and DCO sign-off: `paulo-raoni <25442106+paulo-raoni@users.noreply.github.com>`, with no AI trailer.
  - Compare: https://github.com/paulo-raoni/libresign/compare/main...fix/8715-freeze-remaining-policies (open a PR against `LibreSign/libresign:main`).
- **This file:** `paulo-raoni/libresign` `handoff/8715-slice-2c`. It is an orphan branch containing only this file.
- **Where it ran:** unlike the brief assumed, this session ran on the owner's machine, not in the cloud. So unit, API (PHPUnit with a bootstrapped Nextcloud), cs and psalm all ran locally. On 2026-12-05 the whole Behat suite also ran locally (see "Behat run").

## Scope check against current `main` (done before coding)

- **Already on `main`:** the freezes for `signature_flow` (#9062), `add_footer` (#9217) and `docmdp` (#9375), and the signature-rejection settings (another contributor).
- **The broad `catch (\Throwable) {}` in `RequestSignatureService::saveFile()`:** already narrowed to `getFileOfNode()`, which catches only `DoesNotExistException`.
- **Geolocation, before this change:** both keys already kept their first snapshot, but silently, even in DRAFT, and with no 422. The read side already answered for envelope documents via `FrozenFilePolicySnapshotResolver`.
- **Not frozen at all before this change:** `identification_documents`, `legal_information`, `identify_methods` and `enable_observer_profile`.
- **Item 4 (new document in an envelope that returned to DRAFT):** not implemented. A new document resolved every policy from the current configuration.
- **Conclusion:** scope as briefed, minus the `catch` item, which was already done.

## What changed and why, mapped to the spec

Spec: vitormattos, https://github.com/LibreSign/libresign/issues/8715, comment of 2026-10-08.

### Item 3: the remaining keys are request snapshots, and a change after the freeze returns 422

Every applier follows the #9062/#9217/#9375 pattern. `sync()` starts with `isPolicySnapshotFrozen()`:
- nothing submitted, `null`, or the stored value (after normalization) changes nothing;
- any other value throws `LibresignException`, HTTP 422.

Per key:

| Key | File | Behaviour once frozen | 422 message |
| --- | --- | --- | --- |
| `identification_documents` | `IdentificationDocumentsFilePolicyApplier` | Stored value kept. The stored value is read envelope-first, then from the oldest document. | "The identification documents flow cannot be changed after the signing flow has started." |
| `legal_information` | `LegalInformationFilePolicyApplier` | Same. A non-scalar submission counts as a change. | "The legal information cannot be changed after the signing flow has started." |
| `identify_methods` requirements | `IdentifyMethodsFilePolicyApplier` | It accepts no request override, so there is nothing to reject. `sync()` no longer rewrites the stored factors after an admin change. | none |
| `enable_observer_profile` | `ObserverProfileFilePolicyApplier` | Two attempts are refused with 422: a different submitted value, and adding an observer to a request sent without the profile. A DRAFT still adopts the profile when the live policy is on. A legacy request with no stored value keeps today's behaviour. | "The observer profile cannot be changed after the signing flow has started." |
| `signer_device_geolocation` | `SignerGeolocationFilePolicyApplier` | The frozen check runs before the existing draft logic. An envelope's value is read from its documents. A frozen request that never stored a value is not given the current policy. | "The device-reported location cannot be changed after the signing flow has started." |
| `signer_ip_geolocation` | `SignerIpGeolocationFilePolicyApplier` | Same as device geolocation. | "The IP-based approximate location cannot be changed after the signing flow has started." |

Two helpers were added to `AbstractFilePolicyApplier`:
- `findFrozenSnapshotValue()`: envelope first, then the oldest document, through `FrozenFilePolicySnapshotResolver`;
- `extractSubmittedPolicyValue()`: the raw submitted value, so that a normalizer that maps `null` to a default does not count as a change.

### Item 4: a new document in an envelope that was sent and returned to DRAFT

The new helper is `AbstractFilePolicyApplier::inheritFrozenEnvelopeSnapshot()`. It runs only when the envelope is frozen; otherwise it returns false and normal resolution runs. When it runs, for every key it copies the stored entry (`effectiveValue` and `sourceScope`):
- from the envelope's own `policy_snapshot`;
- otherwise from its oldest document;
- all or nothing.

This is the same precedence as `FrozenFilePolicySnapshotResolver`.

Every request-snapshot applier now calls it first in `apply()`: DocMdp, Footer, SignatureFlow, SignatureRejection (all five keys), IdentificationDocuments, IdentifyMethods, LegalInformation, ObserverProfile and both geolocation keys.
- DocMdp and SignatureFlow also set their `docmdp_level` and `signature_flow` columns from the inherited value.
- Where a frozen assert exists, a different submitted override is still refused with 422.

The freeze marker does not block adding files, as the spec requires. Adding a file still follows the existing envelope lifecycle: DRAFT only.

### Behaviour change to call out: the observer profile

Commit `5c7303b2f` (2026-09-04, Luis Amorim) let existing requests adopt observers once the live policy is enabled. The Behat scenario "Existing request can add observers after the policy is enabled" exercised it on a *sent* request.

The maintainer's later comment (2026-10-08, item 3) makes `enable_observer_profile` a request snapshot, with 422 on change. So adoption now remains only for requests that were never sent, and a sent request refuses the observer. The scenario was split into a DRAFT adoption scenario and a sent-request 422 scenario. **The PR body states this explicitly.**

### Tests added

Unit tests are in `tests/php/Unit/...` and mirror `lib/`. There is a new shared trait, `tests/php/Unit/Service/Policy/FrozenEnvelopeFixture.php`.

**`AbstractFilePolicyApplierTest`** (inheritance helper):
- `testADocumentInheritsTheSnapshotOfAFrozenEnvelope`
- `testADocumentInheritsFromTheOldestDocumentWhenTheEnvelopeStoresNothing`
- `testTheEnvelopeAnswersBeforeItsDocumentsForEachPolicy`
- `testAnEnvelopeSentBeforeTheFreezeWasRecordedStillFreezesItsDocuments`
- `testNothingIsInheritedWhenTheEnvelopeCannotAnswerForEveryPolicy`
- `testNothingIsInheritedWithoutAFileMapper`
- `testOnlyAPolicyStoredOnTheRequestCanBeInherited`

**Freeze tests**, with named datasets in the Footer test style:
- **IdentificationDocuments:**
  - `testAFrozenRequestKeepsItsStoredIdentificationDocuments`
  - `testChangingTheIdentificationDocumentsOfAFrozenRequestIsRefused`
  - `testAnEnvelopeAnswersWithTheValueStoredOnItsDocuments`
  - `testADraftStillResolvesTheSubmittedIdentificationDocuments`
- **LegalInformation:** the same four tests, for the legal information text.
- **IdentifyMethods:** `testAFrozenRequestKeepsItsStoredFactorsWhenThePolicyChanges`
- **ObserverProfile:**
  - `testAFrozenRequestKeepsItsStoredObserverProfile`
  - `testChangingTheObserverProfileOfAFrozenRequestIsRefused`
  - `testAFrozenRequestThatNeverStoredTheObserverProfileStillAdoptsTheLivePolicy`
- **SignerGeolocation / SignerIpGeolocation**, each:
  - `testAFrozenRequestKeepsItsStored…`
  - `testAFrozenRequestThatStoredNo…IsNotGivenTheCurrentPolicy`
  - `testChanging…OfAFrozenRequestIsRefused`
  - `testChanging…OfAnEnvelopeFollowsTheValueStoredOnItsDocuments`
  - `testADraftStillResolvesTheSubmitted…`

**Inheritance tests**, in every request-snapshot applier test:
- `testADocumentAddedToAFrozenEnvelope{Keeps…|Refuses…}`. DocMdp also has a "stays uncertified" case, and SignatureRejection has a case that inherits from the oldest document.

**API tests**, in `tests/php/Api/Controller/RequestSignatureControllerTest.php`, using named datasets and shared fixture helpers in the #9375 style:
- `testPatchRefusesAnotherPolicyValueOnceTheRequestWasSent`: 5 datasets.
- `testPatchAcceptsTheStoredPolicyValueSentAgainOnceTheRequestWasSent`: 5 datasets.
- `testPatchKeepsTheStoredPolicyValueAfterTheAdminChangesIt`: 6 datasets, including identify methods.
- `testPatchRefusesAnObserverWhenTheRequestWasSentWithoutTheObserverProfile`
- `testADocumentAddedToAnEnvelopeThatReturnedToDraftKeepsTheFrozenPolicies`:
  - It checks 9 keys plus the `signature_flow` and `docmdp_level` columns.
  - It calls `RequestSignatureService::save()` with the same payload `FileController::addFileToEnvelope` sends. The API harness cannot upload files: `ApiRequester` sends `files => []`, and `FileUploadHelper` needs `is_uploaded_file`.

**Behat:** `tests/integration/features/sign/observer_participant.feature` has the observer scenarios split as described above. It ran and passed (see "Behat run").

## Commands run and results

**Environment:**
- WSL Ubuntu, Docker image `ghcr.io/librecodecoop/nextcloud-dev:8.3` (PHP 8.3.33).
- Nextcloud `server` master `9f28d1e`, installed with SQLite. LibreSign is cloned at `server/apps/libresign` and enabled.
- Environment-only workaround, not committed (vendor is gitignored): `vendor/nextcloud/ocp/OCP` was symlinked to the server's `lib/public`. Without it the vendored OCP stubs lag server master, and the API bootstrap fatals in `OCMDiscoveryService`.
- Evidence logs are in WSL at `~/libresign-env/server/apps/evidence/`.

| # | Command | Result |
| --- | --- | --- |
| 1 | `composer test:unit` on unmodified `main` (baseline) | OK, 5533 tests. The only warning came from a duplicated `--colors` flag I passed. |
| 2 | New unit tests on the **unfixed** code (`--filter "AbstractFilePolicyApplierTest\|FilePolicyApplierTest"`) | 222 tests: 62 failures and 9 errors (`before-unit.log`) |
| 3 | New API tests on the **unfixed** code | 18 tests: 7 errors and 5 failures (`before-api.log`). The add-file test failed: `signature_flow` came out `ordered_numeric` (the new admin value) instead of the frozen `parallel` (`before-api-addfile.log`). |
| 4 | Same unit tests after the fix | OK, 222 tests, 695 assertions |
| 5 | Same API tests after the fix | OK, 18 tests, 101 assertions |
| 6 | Review round 2: new envelope and legal-information datasets, before the fix | They fail (`before-unit-r2.log`) |
| 7 | `composer test:unit -- --filter "AbstractFilePolicyApplierTest\|FilePolicyApplierTest"` (final) | OK, 228 tests, 717 assertions |
| 8 | `composer test:unit -- --filter Policy` (final; I re-ran it myself) | OK, 1415 tests, 3221 assertions |
| 9 | `composer test:unit` (full, final) | OK, 5634 tests, 17164 assertions |
| 10 | `phpunit … tests/php/Api/Controller/RequestSignatureControllerTest.php` (whole class) | OK, 44 tests, 397 assertions |
| 11 | `phpunit … tests/php/Api/Controller/FileControllerTest.php` | OK, 12 tests (after round 1) |
| 12 | `composer cs:check` (final; I re-ran it myself) | 0 of 1099 files fixable |
| 13 | `composer psalm` (final; I re-ran it myself) | No errors found |

**Guard tests that passed before the fix by design.** Not every new test fails on the unfixed code. The exceptions pin behaviour that must not change, or that geolocation already had:
- the "keeps" datasets for geolocation, IP geolocation and observer;
- the geolocation draft tests;
- the legacy observer-adoption test;
- the "another value" envelope datasets;
- in the API suite, the "accepts the stored value" and "keeps after admin change" datasets for the observer and both geolocation keys.

Every test that pins the fixed behaviour failed before the fix.

**Workflow:**
- Implementation: a Sonnet subagent.
- Review: an independent Opus subagent at medium effort, in two rounds.
  - Round 1 asked for changes: 1 blocker (the Behat observer scenario) and 3 should-fix items.
  - Both were fixed, and round 2 approved, conditional on Behat passing.

## Behat run (2026-12-05, at head `07dd69713`)

Behat ran on the same WSL stack, set up like CI:
- the `notifications`, `activity` and `guests` apps enabled;
- the CI `occ config` values;
- a Mailpit container reachable as `mailpit`;
- `vendor-bin/behat/vendor/bin/behat` with `BEHAT_RUN_AS=` (the PHP built-in server runs as the host user);
- SQLite instead of CI's MariaDB, MySQL or PostgreSQL.

| Run | Result |
| --- | --- |
| `features/sign/observer_participant.feature` | 11 of 11 scenarios passed. A second run also passed 11 of 11. |
| `features/sign` | 112 of 112 scenarios passed |
| `features/file` | 22 of 22 scenarios passed |
| Whole suite (`features/`, 265 scenarios), 12 runs | 9 runs fully green. 3 runs had one failure each. For the last 4 runs I kept each log: the one failure there is `sign/request.feature:188` at line 228. The first 8 runs shared one log file that was overwritten, so their 2 failures cannot be named. |
| `sign/request.feature:188` alone, 6 runs on this branch and 6 runs with `lib/` at upstream `main` `98fd331b0` | Failed 6 of 6 on both, with the same "Link expired" at line 228 |

**About `sign/request.feature:188`** ("renew the link"): it fails identically with or without this change, so the change does not cause it. The scenario sets a 3-second renewal window and then, before its next GET, runs an `occ` command and opens an email; on this stack that takes longer than the window. The failure is about link-expiry timing, not policy code, so no fix was made in this slice.

**Fail-before for the new Behat scenario** ("Request sent without the observer profile refuses observers after the policy is enabled", `observer_participant.feature:173`): with `lib/` set back to upstream `main` `98fd331b0` and the tests at the branch head, it fails at line 192: "Expected HTTP status 422, got 200". The observer was added. At the branch head it passes.

**Environment notes:** the stack slowed down during the session; one observer run took 22 minutes against 2 minutes earlier. Two attempts stopped before any scenario ran ("Local TSA server did not become ready", "Fixture HTTP server did not become ready in time"). Those are startup timeouts of the test harness, and the runs passed when repeated.

## What was NOT run

- **Behat on MariaDB, MySQL and PostgreSQL.** Only SQLite was run locally; CI covers the other databases.
- **The real HTTP upload path of `POST /api/v1/file/{uuid}/add-file`.** It is covered only through the service call it makes.
- **Integration PHPUnit suite** (`tests/php/Integration`), Playwright and frontend tests. No frontend file changed.
- **`composer openapi` / `npm run typescript:generate`.** Not needed: there is no API contract change.

## Known limitations and open questions (also in the PR body)

1. **A request frozen before a value was stored behaves differently per policy:**
   - footer, identification documents, legal information, geolocation: any submitted value is refused, and nothing is written;
   - observer: adopts the live policy (as today);
   - identify methods: nothing is written.

   The spec does not cover this. It is a question for the maintainer.
2. **When inheritance is incomplete** (a legacy envelope whose documents never stored a key), the new document resolves the current policy. For geolocation, that value can then answer for the whole envelope through the resolver's "oldest document" rule.
3. **An envelope sent before the freeze marker existed and later returned to DRAFT is not considered frozen** (the legacy rule is based on status). Documents added to it resolve the current policy.
4. **Adding a file to a frozen envelope runs up to about 10 extra uncached `getChildrenFiles` queries.** This happens only on that rare path. Normal new files and envelope creation are unaffected, because a document gets its parent only after `applyAll`.
5. **The frontend does not change.** The sidebar sends only `signature_flow` and `add_footer` overrides. It may still offer to add an observer on a sent request, which now gets 422 with the message above.

---

## PR title

```
fix: freeze the remaining request policies once the request is sent
```

## PR body

```markdown
Refs: #8715

## 📝 Summary

Last slice of #8715, items 3 and 4 of the 2026-10-08 comment: the remaining request-snapshot policies keep the value stored on the request once it enters the signing flow, and a document added to an envelope that was sent and returned to DRAFT takes the envelope's frozen values.

**Item 3: frozen keys.** `identification_documents`, `legal_information`, `enable_observer_profile`, `signer_device_geolocation` and `signer_ip_geolocation` follow the #9062/#9217/#9375 pattern. Once frozen, `sync()` resolves nothing. If nothing is submitted, `null` is submitted, or the stored value is sent again (in any accepted shape), nothing changes. Any other value gets 422:

- "The identification documents flow cannot be changed after the signing flow has started."
- "The legal information cannot be changed after the signing flow has started."
- "The observer profile cannot be changed after the signing flow has started."
- "The device-reported location cannot be changed after the signing flow has started."
- "The IP-based approximate location cannot be changed after the signing flow has started."

`identify_methods` accepts no request override, so there is nothing to reject. A frozen request simply no longer has its stored factors rewritten after an admin change.

Envelope values are looked up envelope first, then from the oldest document, as `FrozenFilePolicySnapshotResolver` does. An envelope created with its files stores some of these values only on its documents.

**Item 4: new documents in a frozen envelope.** The new `AbstractFilePolicyApplier::inheritFrozenEnvelopeSnapshot()` runs first in `apply()` of every request-snapshot applier: DocMDP, footer, signature flow, signature rejection, the five keys above, and identify methods. When the parent envelope is frozen, the new document copies the stored entry of each key from the envelope, or else from its oldest document. It is all or nothing. Signature flow and DocMDP also set their columns from that value. A differing submitted value still gets 422. The freeze marker does not block adding files; that still follows the envelope's DRAFT rule.

**Behaviour change: observers.** Commit 5c7303b2f let an existing request adopt the observer profile once the admin enabled it, including a request already sent. Per item 3 the observer profile is now a request snapshot, so this is kept only for requests that were never sent. A sent request that adds an observer while it stores the profile as disabled now gets 422. The Behat scenario "Existing request can add observers after the policy is enabled" is split into a draft scenario (adopts, as before) and a sent-request scenario (422).

| Request | Submitted value | Result |
| --- | --- | --- |
| Frozen (marker, status sent without marker, document of a frozen envelope, back in DRAFT included) | nothing, `null`, or the stored value | kept, no resolution, no write |
| Frozen | another value | 422, stored value unchanged |
| Frozen, sent without the observer profile | adds an observer | 422 |
| Draft never sent | anything | re-resolved on save, as before |
| New document in a frozen envelope back in DRAFT | nothing | takes the envelope's frozen values |

No payload or API contract change.

## 🧪 How to test

```bash
composer test:unit -- --filter 'AbstractFilePolicyApplierTest|FilePolicyApplierTest'
vendor/bin/phpunit -c tests/php/phpunit.xml tests/php/Api/Controller/RequestSignatureControllerTest.php
cd tests/integration && vendor/bin/behat features/sign/observer_participant.feature
```

- **Applier unit tests:** a frozen request keeps its stored value (named datasets: nothing submitted, same value, same value in another shape, back in DRAFT, sent before the marker existed); another value is refused; a draft still resolves; an envelope answers with the value stored on its documents; a document added to a frozen envelope inherits, and refuses another value.
- **`AbstractFilePolicyApplierTest`:** inheritance precedence (envelope, then oldest document), all-or-nothing, a legacy envelope, no mapper, runtime policies rejected.
- **`RequestSignatureControllerTest`:**
  - another value by PATCH is refused once sent (5 keys);
  - the stored value sent again is accepted;
  - the stored value survives an admin change (6 keys);
  - an observer added to a request sent without the profile is refused;
  - a document added to an envelope that was sent and returned to DRAFT keeps the frozen values of 9 keys and the flow/DocMDP columns. This test calls the same service call as `POST /file/{uuid}/add-file`; the API test harness cannot upload files.

Manually: send a request, change these policies as admin, PATCH the request with other values (422) or add an observer (422). Then remove the signers of a sent envelope, add a file, and check the new document's policy snapshot matches the envelope's.

## Validation evidence

- [x] Focused regression/acceptance test – red before the change, green after
- [x] Relevant lint/type/static-analysis checks – `composer psalm`, `composer cs:check`
- [x] Broader suite required by the changed surface – full PHPUnit unit suite and full Behat suite, see below
- [ ] CI reviewed

**Ran locally on current `main`:**
- full `composer test:unit` (5634 tests);
- `--filter Policy` (1415 tests);
- `RequestSignatureControllerTest` (44 tests);
- `FileControllerTest` (12 tests);
- the full Behat suite on SQLite (265 scenarios), including `sign/observer_participant.feature` (11/11), `features/sign` (112/112) and `features/file` (22/22);
- `composer psalm`;
- `composer cs:check`.

In repeated full Behat runs, `sign/request.feature:188` ("renew the link") failed now and then at its link-expiry timing step. It fails the same way on `main` without this change.

**Not run locally:**
- Behat on MariaDB, MySQL and PostgreSQL;
- the PHPUnit integration suite and Playwright.

No frontend change.

## ⚙️ API / Back-end changes

- [x] The remaining request-snapshot keys are frozen with the request; a different value after the freeze returns 422.
- [x] A document added to a frozen envelope inherits the envelope's frozen policy values.
- [x] Unit and/or integration tests added or updated
- [x] Authorization and negative paths checked when applicable – 422 at the appliers and through the API
- [ ] Capabilities updated when applicable – not applicable
- [ ] Documentation updated when applicable – not applicable
- [ ] API documentation regenerated with `composer openapi` when necessary – not needed, no contract change

## ❓ Open questions

1. **A request frozen before a value was stored for it.** Footer, identification documents, legal information and geolocation refuse any submitted value and write nothing. The observer profile still adopts the live policy, as today. Identify methods writes nothing. Should these be aligned, and in which direction?
2. **When a document is added to a frozen envelope that never stored a key** (requests from before these snapshots existed), the document resolves the current policy. For geolocation that value can then answer for the envelope through the "oldest document" rule. Acceptable as a legacy limitation?
3. **An envelope sent before the freeze marker existed and later returned to DRAFT** is not considered frozen (the legacy rule is status-based), so files added to it resolve the current policy. Should it be treated as frozen?
4. **The request sidebar may still offer adding an observer to a sent request.** That now gets 422. Should the frontend hide it in a follow-up?

## ✅ Checklist

- [x] I have read and followed the [contribution guide](../CONTRIBUTING.md).
- [x] The diff does not contain unrelated refactors or generated changes.
- [x] Commits follow Conventional Commits where applicable.
- [x] All commits include the required DCO sign-off.

## 🤖 AI (if applicable)

- [x] The content of this PR was partially or fully generated using AI
```

## Issue comment (advisable: the PR changes a behaviour another contributor added)

```markdown
@vitormattos the remaining items 3 and 4 are up in #<PR>: `identification_documents`, `legal_information`, `identify_methods`, `enable_observer_profile` and both geolocation keys are now frozen with 422 on change, and a document added to an envelope that was sent and returned to DRAFT inherits the envelope's frozen values.

One behaviour change to confirm: following item 3, a request that was already sent no longer adopts the observer profile when the admin enables it later (5c7303b2f allowed that). Drafts still do. I split the Behat scenario accordingly. The PR also lists three legacy edge cases (requests frozen before a value was stored) where I'd like your call.
```
