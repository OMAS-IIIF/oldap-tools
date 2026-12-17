### Update 2026-12-17 23:53
- Decisions: Preserve external holdings metadata separately from the import key and local archive hierarchy.
- Implementation: Added optional string fields for collection, repeatable subcollections and inventory number to the Fasnacht ArchiveObject YAML. Documented the contract and tested both transport mappings. All 131 offline tests passed.
- Open: Existing installations need a targeted three-property model update before the new writer can supply these fields. Existing records need separate enrichment.
- Risks/Assumptions: Collection labels are scoped to each custodian. No service or installed model was changed by the offline tests.

### Update 2026-12-11 00:18
- Decisions: Publish the exact accepted image IDs under versioned tags.
- Implementation: Verified installation, third-party version parity and offline tests on AMD64 and ARM64. Recorded immutable digests and acceptance in docs/release-1.2.8-results.json.
- Open: Environment activation is tracked in oldap-setup.
- Risks/Assumptions: Stable registry aliases remain unchanged.

### Update 2026-12-11 00:11
- Decisions: Align the packaged CLI runtime with the coordinated OLDAP release while retaining its existing command behavior.
- Implementation: Prepare oldap-tools 1.2.8 with oldaplib >=1.2.14,<2.0.0 and refresh its library lock.
- Open: Package and image verification, publication and environment activation.
- Risks/Assumptions: Keep the previous release available for rollback.

### Update 2026-12-08 00:41
- Decisions: Record the authorized Production promotion of the already accepted release without changing package versions or release artifacts.
- Implementation: Recorded the accepted 1.2.7/lib1.2.11 image as pulled and verified for Production on-demand use. The API loader applied only ArchiveObject/dcterms:type minCount1->0 with ZIP backup, full semantic readback and zero-operation replay; maximum one and taxonomy remain unchanged. Coordinated evidence: ../oldap-setup/docs/production-kimnet-deployment-20261208.json.
- Open: Metadata reconciliation and timer resumption are separate follow-on work, not claimed by this deployment receipt.
- Risks/Assumptions: Java service 1.2.9 remains unchanged. The KIMnet timer was stopped at handoff; raising the model minimum later requires checking unclassified objects. Documentation-only update.

### Update 2026-12-07 23:49
- Decisions: Publish 1.2.7 and activate only Home with oldaplib 1.2.11; leave Production, scheduled imports and existing metadata unchanged.
- Implementation: Source/tag pushed; exact tested images published and Home image selectors verified. API/library 1.2.11, tools 1.2.7, harvester 0.1.21 and frontend 0.1.62 are installed. Minimal model minCount 0 backed up and read back with maxCount 1/taxonomy preserved and zero-operation replay. Home KIMnet private image and runner updated under existing locks with durable recovery evidence; writes_ready remains false. Public browser and final no-change deployment plan passed. See docs/release-1.2.7-results.json.
- Open: User acceptance on Home before any Production rollout; no full import or reconciliation is part of this release.
- Risks/Assumptions: Existing Java 1.2.9 and Redis were not replaced. External source changes remain report-only; HDA remains excluded. Rollback paths are preserved privately on Home.

### Update 2026-12-07 23:35
- Decisions: Release 1.2.7 with published oldaplib1.2.11 and deploy only to Home; retain all unrelated dependency pins.
- Implementation: Aligned package/runtime/bump versions and lock; documented optional classification and KIMnet rollout requirements in docs/release-1.2.7.md. Existing source/model tests and local pilot remain evidence for behavior.
- Open: Verify frozen artifacts/images, publish exact version tags, deploy Home and record immutable digests and readback. Production unchanged.
- Risks/Assumptions: Model changes require the explicit minimal delta and prior snapshot; no scheduled jobs or metadata reconciliation are implicitly activated.

### Update 2026-12-07 17:28
- Decisions: Apply only the reviewed optional-material minimum to the authorized loopback development model; prepare source/museum references for the separate local pilot.
- Implementation: Saved complete before/after model snapshots and verified minCount1→0 is the sole semantic change, with maxCount1/ObjectTaxonomy preserved and zero-operation replay. Created Kimnet ExternalSource and Baselland, DISTL and Binningen Organisations through normal API writes with editor/public ACLs; anonymous reads and Agent superclass resolution passed. Private references, exact IRIs and journal are retained in the local preparation review bundle.
- Open: Parent task owns pilot ArchiveObject/image imports and UI acceptance. Home and production remain untouched.
- Risks/Assumptions: Organisation mediaStorage values are logical names only; no media directories/files created. No archive resources imported, existing resources overwritten, services restarted or mutations retried.

### Update 2026-12-07 17:22
- Decisions: Permit unknown ArchiveObject material classification class-wide without inventing a taxonomy node; preserve existing typed data and required media types.
- Implementation: Changed only the ArchiveObject dcterms:type minimum from one to explicit zero in the canonical Fasnacht model. Added offline checks for real-model direct/API zero serialization, unchanged maximum/target, narrow minimum-only API plan, omission preservation, no-op replay and exported zero. All 58 ontology API tests pass. Documented the narrow loopback-only model update and correct create/update absence semantics.
- Open: Parent task applies and verifies the reviewed minimum-only delta on the local development system; source edits do not alter an installed model. Home and production remain untouched.
- Risks/Assumptions: Optionality applies to internal and external ArchiveObjects. Raising the minimum again after unclassified imports requires data reconciliation. No API/database/service calls, package release, commit or push performed here.

### Update 2026-12-07 01:21
- Decisions: Distinguish installed Home tools selection from production on-demand availability.
- Implementation: Recorded exact 1.2.6 digest on both targets. Home final plan is unchanged; production image is pulled and its tools/library versions plus native CLI help passed offline.
- Open: Production tools remain explicitly invoked by digest; no persistent service or tools selector was installed.
- Risks/Assumptions: Availability checks are not an import/export execution; no live data mutation was used to verify tools.

### Update 2026-12-07 01:00
- Decisions: Publish the accepted 1.2.6 release without rebuilding or deploying.
- Implementation: Pushed main and the exact source tag; published verified AMD64/ARM64 image IDs and an immutable version index through the frozen Jena workflow. Updated release receipt with registry digests.
- Open: Environment deployment is separate.
- Risks/Assumptions: Latest and all previous-release version/platform tags were verified unchanged; existing acceptance limitations remain.

### Update 2026-12-07 00:48
- Decisions: Complete tools 1.2.6 PyPI publication and local AMD64/ARM64 build, without Docker push, Git push or deployment.
- Implementation: Public wheel/sdist download hashes verified. Portable lock changes only oldaplib to1.2.9. Source201 tests+7subtests, installed wheel191+7, and each unmodified image191+7 pass; CLI/dependencies/user and offline batch validation pass. Receipt: docs/release-1.2.6-results.json; immutable inputs and logs retained in its bundle.
- Open: Docker registry publication and environment activation remain separate actions; local v1.2.6 tag is not pushed.
- Risks/Assumptions: AMD64 acceptance is emulated; source-only RDFLib/nativeJena cases pass separately. Existing development/service envs untouched. Image wheels are source-matched frozen rebuilds with exact dependency pins, distinct from public distribution bytes.

### Update 2026-12-07 00:39
- Decisions: Prepare tools 1.2.6 with oldaplib >=1.2.9,<2.0.0, PyPI publication and local multiarchitecture images as the user requested; no deployment or Docker push.
- Implementation: Updated package/runtime version and dependency requirement. All 201 source tests and seven subtests pass with isolated RDFLib/native Jena fixtures; package inventories exclude private/RTF files. Release verification uses a separate environment, preserving the existing tools runtime.
- Open: Finish portable lock refresh after library publication, publish/verify exact artifacts and complete local image acceptance.
- Risks/Assumptions: HTTP import behavior depends on the corresponding API library. Native fixture tests use their pinned retained Fuseki JAR; no configured live service is touched.

### Update 2026-12-02 17:21
- Decisions: Publish versioned tools package and images for oldaplib 1.2.8.
- Implementation: Published Git tag v1.2.5, both PyPI artifacts and verified AMD64/ARM64 images. See docs/release-1.2.5-results.json.
- Open: Environment activation is tracked in oldap-setup.
- Risks/Assumptions: Release acceptance used disposable fixtures. Named data imports were not executed.

### Update 2026-12-02 17:18
- Decisions: Require oldaplib 1.2.8 for project-scoped model permissions in the direct-library import path.
- Implementation: Bumped tools to 1.2.5 and refreshed the Poetry lock. Third-party package entries are identical. HTTP imports rely on the library installed by the server.
- Open: Publish and verify the package and versioned multiarchitecture image.
- Risks/Assumptions: Source acceptance passed 201 tests and seven subtests with disposable RDFLib and Jena fixtures and offline transport.

### Update 2026-11-27 14:19
- Decisions: Complete the tools 1.2.4 Git release and local AMD64/ARM64 builds.
- Implementation: Verified 209 tests and seven subtests, installed wheel, both image versions, dependency consistency and CLI data validation. Image IDs and provenance are recorded in docs/release-1.2.4-results.json.
- Open: Package and container registry publication are separate release actions.
- Risks/Assumptions: Functional checks used isolated test storage and offline example data.

### Update 2026-11-27 14:15
- Decisions: Release tools 1.2.4 with oldaplib 1.2.6 for compatibility with the staging inventory and transaction fixes.
- Implementation: Updated package, runtime and bumpversion metadata, the dependency minimum and Poetry lock. Redis resolves to 8.2.0.
- Open: Git release and local AMD64/ARM64 image verification.
- Risks/Assumptions: Reconciliation of a confirmed abort requires the matching Jena service.

### Update 2026-11-20 00:21
- Decisions: Published coordinated oldaplib/tools 1.2.3 and API 1.2.4; deployed accepted API/identity to production only. No migration or home update.
- Implementation: Git source/tags pushed; PyPI hashes verified; AMD64/ARM64 images published by immutable digest. Recorded release/deployment evidence in docs/release-1.2.3-results.json.
- Open: None for this release. Tools is not installed on production; its image is available for explicit use.
- Risks/Assumptions: 68 wheel tests, 36 API tests, 201 tools tests and 126 installed tests per architecture pass, plus subtests and packaged Jena checks. Live archive/fulltext/TGB checks pass; final deployment plan has no changes. No business-data writes.

### Update 2026-11-20 00:09
- Decisions: Prepare coordinated patch 1.2.3 requiring oldaplib 1.2.3 for inherited-superproperty insertion; no contract or migration changes.
- Implementation: Targeted lock refresh changes only oldaplib to 1.2.3; all third-party package entries are identical. Updated package/runtime/bump metadata, dependency minimum and release notes.
- Open: Orchestrated release/image acceptance and deployment. Source tests passed: 201 tests and seven subtests, including native Jena roundtrips.
- Risks/Assumptions: Third-party lock versions must remain unchanged; deployment is handled by the release coordinator.

### Update 2026-11-19 22:56
- Decisions: Completed authorized coordinated publication; no deployment or frontend release. Keep Python getter compatibility change explicit.
- Implementation: Pushed final tags/source; published and SHA-256 verified library/tools packages and accepted API/tools multiarch images. Added docs/release-1.2.2-results.json with exact source/image provenance.
- Open: Deployment and matching frontend promotion remain separate. Other Python callers must handle set-valued parent reads.
- Risks/Assumptions: 223 library source tests, 88 built-wheel tests, 36 API tests, 201 tools tests plus seven subtests passed; 125 installed regressions per architecture and packaged Jena checks passed. Three optional source checks skipped; live legacy service suites excluded. Latest tags unchanged.

### Update 2026-11-19 22:44
- Decisions: User selected coordinated library/API/tools publication for set-valued superproperties; no deployment. Document Python getter compatibility break explicitly.
- Implementation: Prepared release notes and consumer minimum versions. Library release targets distinguish RC finalization and isolate distributions by version; corrected stale LangString expectation. API serializer fixture now uses real local system/shared RDF and mocked caches; Create null contract matches runtime.
- Open: Finish package/image validation, publish and record immutable receipts.
- Risks/Assumptions: Existing service-backed legacy tests must not target live databases. Other clients need matching multiple-parent handling before use.

### Update 2026-11-18 23:33
- Decisions: Keep direct/API YAML imports and exports compatible with set-valued predicate superproperties.
- Implementation: Accept scalar/list/null subproperty_of, normalize direct inputs to parent sets, and compare API singleton/array parents as unordered sets. Documented the contract and added isolated YAML/RDF export-import/replay regressions for single and multiple parents.
- Open: Matching library/API/frontend changes must ship together; no release or deployment.
- Risks/Assumptions: 85 focused offline tests and three subtests pass; five native Jena cases intentionally deselected. Existing dependency deprecation warnings remain. No live services contacted.

### Update 2026-11-15 00:14
- Decisions: Completed authorized 1.2.1 publication; no deployment or latest-tag changes.
- Implementation: Pushed source commits/tags; published and hash-verified PyPI packages and API/tools multiarch images. Recorded immutable digests and source IDs in docs/release-1.2.1-results.json.
- Open: No release work remains; environment deployment is separate and was not performed.
- Risks/Assumptions: 99 installed regressions per architecture, packaged Jena acceptance and TGB tools checks pass. Source opt-in integration skips are recorded; no active environment was restarted.

### Update 2026-11-15 00:00
- Decisions: User authorized patch release 1.2.1 and multiarch image publication, with no deployment.
- Implementation: Bumped package metadata; require oldaplib >=1.2.1,<2.0.0 for the taxonomy/reifier model-read correction. Refresh lockfile to published 1.2.1; final images pin the library exactly.
- Open: Consumer checks, package/image publication and installed-image acceptance.
- Risks/Assumptions: Preserve existing/latest image tags and accepted third-party constraints; no service restart or remote deployment.

### Update 2026-11-14 19:29
- Decisions: Completed owner-authorized coordinated 1.2.0 release and home.org rollout; production unchanged.
- Implementation: All three main branches and v1.2.0 tags pushed; library wheel/sdist published and hash-verified. API/tools locks update only oldaplib. Published accepted AMD64/ARM64 images; installed home API/identity and tools selection. Added/read back nine ontology triples with before-graph and exact rollback.
- Open: No requested release/deployment work remains. Future home deployments must use releases/home-1.2.0.json; other direct-library writers require compatibility before annotated-data use.
- Risks/Assumptions: 99 installed regressions per architecture plus packaged Jena and tools checks pass. Public home health/status/Fasnacht pass; six sibling container IDs unchanged. No live business-data write acceptance; retain ontology/data on image rollback. See release-1.2.0.md and receipt.

### Update 2026-11-14 19:14
- Decisions: Owner authorized merging all three reification branches, coordinated 1.2.0 publication and home.org deployment including additive OLDAP ontology update.
- Implementation: Fast-forwarded main to reviewed feature commits; bumped package versions to 1.2.0. API/tools require oldaplib >=1.2.0,<2.0.0; exact library pins will be frozen in images.
- Open: Package publication, consumer locks, installed image acceptance, registry publication and home deployment verification.
- Risks/Assumptions: Production is outside scope. Preserve unrelated setup changes, existing registry tags and business data; retain ontology/image rollback evidence.

### Update 2026-11-14 18:53
- Decisions: Completed explicitly requested final-check across all four stages and three repositories; two full review passes. Ready for coordinated local source merge; no merge performed.
- Implementation: Corrected model-cache overhead/transaction completion eviction, graph and nested-node ownership, model attachment guards, copy notifications, legacy dialect, scalar comparisons, permission revocation, protected fields, API errors/hierarchy restore and OpenAPI quoting. Updated tests and current cache/profile documentation; see oldaplib/docs/reification-final-check.md (relative to OLDAP workspace).
- Open: Coordinated release versions, installed-artifact and live HTTP/Redis/GraphDB/platform acceptance remain separate. No unresolved source findings.
- Risks/Assumptions: Combined isolated suite 366 passed plus 9 subtests; three opt-in checks passed separately. Three wheels built; full OpenAPI validation passed. No measured warm-path regression, with transport/cold-cache/production limits documented. No commits, push, merge or live changes.

### Update 2026-11-14 18:41
- Decisions: Explicit final-check workflow covers all four stages across all three repositories. First audit completed before fixes; see oldaplib/docs/reification-final-check.md.
- Implementation: Starting collective corrections for cache/read overhead, graph/nested ownership, model attachment guards, copy tracking, legacy dialect, scalar comparison and API restore/error boundaries.
- Open: Regression verification, second complete review, package/schema checks and final readiness conclusion.
- Risks/Assumptions: No live test targets, service changes, commits, push or merge; existing source-matched local environment used.

### Update 2026-11-14 01:25
- Decisions: Accept stage 3 locally; annotation loading is explicit and ordinary reads/searches retain exact query text/count. OLDAP remains the validator; stage 4 search is next.
- Implementation: Completed managed annotation lifecycle, typed JSON, parent ACL/ownership checks, transactional cleanup, history restore/no-ops and API documentation. Added native cross-graph/shared identity and self-link deletion regressions. Acceptance: 18 native tests, 100 focused library/API tests, 200 tools tests/seven subtests; source-hashed paired performance receipt resolves no slowdown.
- Open: Stage 4 filters/projection; separate artifact release and live HTTP/Redis acceptance. Instance-data YAML and annotated class transformations explicitly reject unsupported operations.
- Risks/Assumptions: Pinned isolated Jena 6.2.0; local warm timings are not production capacity evidence. External/blank/shared/orphan reifiers remain read-only. No live changes, commits or publication.

### Update 2026-11-14 01:18
- Decisions: Stage 3 uses explicit lazy annotation loading; ordinary reads/searches retain their query text/count. Parent ACLs, fresh policy checks and resource transactions govern writes.
- Implementation: Added identified annotation CRUD, typed RDF-term JSON, history snapshots/restoration and native integration tests. Unsupported annotated transformations and instance-data YAML remain explicitly blocked. Local benchmark compares current sources with pre-stage-3 HEAD on the same Jena dataset.
- Open: Complete edge-case/API regression acceptance, documentation and final performance receipt before closing stage 3.
- Risks/Assumptions: Managed exclusive IRI reifiers only; blank/shared/external/orphan records are read-only. Matching local sources required; no live service changes.

### Update 2026-11-14 00:53
- Decisions: Complete stage 2 locally on codex/reification-properties; preserve omitted definitions and require explicit null plus --remove-unused for shape deletion.
- Implementation: Extended schema, converters, builders/synchronizers, read-only planner and exporters; added complete Travel fixture and six real RDF/Flask/Jena integration cases. Acceptance: 199 tools tests/seven subtests and 84 focused library/API tests pass; native cases use pinned Jena 6.2.0 in disposable TDB2 with Python sockets blocked.
- Open: Stage 3 instance annotation CRUD/validation; stage 4 search. Coordinated package release and deployment remain separate.
- Risks/Assumptions: Existing per-request/per-object commits; fresh plans support recovery, not whole-file atomicity. Final in-use/foreign-reference checks remain server-side. Matching sibling development sources required; no live HTTP or Redis acceptance.

### Update 2026-11-11 17:23
- Decisions: Complete authorized 1.1.0 Git/PyPI/Docker release without deploying live services.
- Implementation: Published and hash-verified oldaplib 1.1.0 on PyPI; API/tools multiarch v1.1.0 and harvester 0.1.15 standard/OCR images are published. Retained Jena service 1.1.0 artifact and immutable release receipts.
- Open: Later deployment must include Jena service 1.1.0 for history-aware transfer; frontend remains separate.
- Risks/Assumptions: Focused source and installed-image tests, native transfer/service and packaged Jena integration pass. Existing/latest tags unchanged; no live data writes. See docs/release-1.1.0.md.

### Update 2026-11-11 17:12
- Decisions: Include history whenever project data is exported; preserve old dump compatibility.
- Implementation: Added native history import allowlist and dump selection, tests, and oldaplib 1.1.0 dependency/lock.
- Open: 169 tools tests and five native transfer checks pass; Docker publication pending.
- Risks/Assumptions: Requires Jena service 1.1.0 for history graph transfer. --no-data excludes history; limits unchanged.

### Update 2026-11-10 12:26
- Decisions: Publish the requested 1.0.1 Python distribution and multi-platform operator image; no daemon deployment is required.
- Implementation: Published wheel/sdist to PyPI with verified hashes; built and published AMD64/ARM64 images plus v1.0.1 manifest using exact tools/library 1.0.1 wheels, pinned base and prior accepted third-party constraints. Added release report and machine-readable receipt.
- Open: Restore the legacy Makefile release/deployment workflow during the planned workflow consolidation. Production service configuration is unchanged.
- Risks/Assumptions: Isolated installed-wheel suite passes 173 tests and seven subtests; both images pass offline snapshot preparation, CLI/version and pip checks. AMD64 checked under emulation. Production inspection found no running tools service requiring replacement. No live ontology mutations were performed.

### Update 2026-11-10 12:11
- Decisions: Bump tools to 1.0.1 and consolidate the reviewed Jena work into main and the primary OLDAP checkout.
- Implementation: Updated package/runtime/bump metadata; include Jena export default, documented fulltext workflows and the production ontology/taxonomy snapshot with zero-operation verification receipt. Remote main and migration checkout shared the same base before this commit.
- Open: Package/image publication and deployment are separate from this requested Git consolidation.
- Risks/Assumptions: 173 tests and seven subtests pass with sockets blocked; updated the real Fasnacht fixture test to require explicit fulltext apply and verify nine fields. Preserve older migration checkout as a reference until remaining repositories are consolidated. No dependency constraint or lock change is required by this patch.

### Update 2026-11-10 12:07
- Decisions: Refresh the Fasnacht ontology and referenced taxonomies from the authoritative production Jena API, including managed fulltext; retain the existing local sibling-file layout.
- Implementation: Replaced fasnacht/fasnacht-onto.yaml and ten taxonomy YAML files with the export (16 classes, nine fulltext fields). Removed legacy connector configuration. Preserved prior local files alongside the original export under the private OLDAP-Jena exports/20261110-120630-fasnacht-production directory. Added verification receipt and updated usage documentation.
- Open: Consolidation, commit and release remain separate; no production model/index changes were applied.
- Risks/Assumptions: Both original export and final local package produce zero planned operations against production. Local schema/list preparation and whitespace checks pass. Export normalizes formatting/order and omits handwritten comments; production project labels/start date supersede older local proposals. This is an ontology/taxonomy snapshot, not a full data/roles/media backup.

### Update 2026-11-10 11:53
- Decisions: Complete Jena YAML verification before consolidating the tools checkout; default API exports to Jena while retaining explicit legacy GraphDB workflows.
- Implementation: Changed CLI/API dump defaults, preserved direct GraphDB default, corrected obsolete branch-only dependency guidance and documented fulltext import/export and legacy Fasnacht YAML. Added regressions for CLI selection, default fulltext roundtrip/no-op replay, and export failure without incomplete YAML.
- Open: Consolidate reviewed changes into main/OLDAP and release separately. No live ontology/index mutations, publication or deployment performed.
- Risks/Assumptions: 173 tests and 7 subtests pass with socket connections blocked; git diff --check passes. Offline suite uses API fixtures and the editable sibling library; not a new live Fuseki activation test. GraphDB API users now need --search-backend graphdb. Model/list writes remain separate transactions; final activation failure does not roll them back. Import continues to require an existing project and --fulltext apply.

### Update 2026-11-09 18:17
- Decisions: Complete the approved final release; preserve existing tags and database namespace.
- Implementation: Published exact core 1.0.0 wheels/images and app 0.2.8, mainline commits/tags; scoped production activation changes only API, identity and app. Evidence in oldap-setup/docs/oldap-1.0.0-release-results.json.
- Open: Observe routine operations; retain accepted Zod 3 finding and intermittent browser timeout observation. Home unchanged.
- Risks/Assumptions: Real service and both-architecture integration checks pass; public desktop/mobile repeat passes. Read-only production smoke does not cover authenticated writes/uploads; old Compose/images retained for rollback.

### Update 2026-11-09 18:00
- Decisions: Prepare the owner-approved final 1.0.0 release; preserve independent component version lines and exact accepted runtime behavior.
- Implementation: Updated package/runtime/bump metadata where applicable; core API/Tools require final library >=1.0.0,<2.0.0 and locks retain its exact wheel hash. App includes the previously tested dependency patches; Zod 3 remains the owner's accepted temporary risk. Native service 1.0.0 compiles byte-identically to the deployed RC JAR.
- Open: Final clean-source artifacts, installed-image acceptance, immutable publication and coordinated production rollout; record exact results in oldap-setup.
- Risks/Assumptions: No deployment from this commit. Existing production images/data retained; final version labels require genuinely final package metadata.

### Update 2026-11-09 17:33
- Decisions: Preserve complete migration history in main via a non-squashed merge; keep pre-jena-merge-20261109 at the previous remote primary tip. No final release/version change or deployment.
- Implementation: Refreshed origin; primary has no unique commits and merge-tree exactly matches reviewed migration a4be9592f3f6. Added current integration context only; runtime sources remain unchanged.
- Open: Verify coordinated remote refs and record final merge IDs in setup/docs/jena-mainline-merge-20261109.md. Final 1.0.0 artifact publication and old checkout cleanup remain separate.
- Risks/Assumptions: Existing deployed/candidate acceptance covers identical runtime trees; this is not a fresh full-system test. All nine checkouts were clean. Existing GraphDB checkouts and migration branches are retained.

### Update 2026-11-03 23:54
- Decisions: Prepare 1.0.0rc1 for library/API/tools and the OLDAP Jena wrapper; final 1.0.0 waits for acceptance. Keep independent media/harvester versions and running environments unchanged.
- Implementation: Checkpointed HTTP pooling (e62651a) and API evidence (44cecf7). Aligned runtime/package/bump/OpenAPI/wrapper metadata; API/tools use portable 1.x requirements. Poetry solver regenerated locks offline from existing packages plus the exact new library wheel, with no path/source entry; library lock now tracked. Setup pins candidate wrapper and supports existing isolated image tags with prerelease metadata. Fixed tools bump command typo; documented local wheel/editable workflows and artifact hashes.
- Open: Final clean candidate images/home acceptance, media/harvester 1.x compatibility, production recovery/update gates and explicit package/image publication. Index installation cannot fetch the unpublished library RC; use local wheels/editables as documented.
- Risks/Assumptions: 297 installed offline tests + 26 subtests, 3 installed HTTP tests, 22 rebuilt-service checks including 300 commits, pip check, OpenAPI and three rc-to-final dry runs pass. Offline lock tests: 2 + 2 subtests; image candidate tests: 7. API/tools locks retain third-party versions; fresh pip wheel test uses declared constraints, not exact lock versions. No push, tag, merge, published image or deployment. Existing Poetry/Typer/RDFLib deprecations remain.

### Update 2026-11-03 23:29
- Decisions: Checkpoint the reviewed Tools Jena implementation locally before coordinated 1.0 packaging; retain version 0.3.22 and existing public project-transfer signatures.
- Implementation: Reviewed fulltext preflight/final activation/backup, graph transfer, YAML relationship changes and disabled publication targets. Fixed eager Jena import breaking older GraphDB libraries and native dump-header size omission; both reproduced by new regressions. Corrected outdated fulltext/context descriptions and added merge-readiness record.
- Open: Setup review/checkpoint, 1.x dependency/lock/version coordination, clean final artifact and home/consumer acceptance; no push, merge, tag, publication or deployment.
- Risks/Assumptions: 171 socket-blocked tests + 7 subtests pass; Poetry check/build, extracted-wheel CLI nine-field plan/schema, and whitespace checks pass. Existing Typer/RDFLib/Poetry deprecations remain. Wheel uses current sibling library for inspection; metadata still excludes 1.x. Full 162-check API acceptance from preceding step covers real CLI workflows but predates these two boundary fixes. Native transfer remains bounded, append-only and excludes accounts/fulltext configuration/media.

### Update 2026-11-02 23:25
- Decisions: Migration tools ship as source-matched Jena RC images with bundled library; no PyPI publication or normal Docker tag replacement.
- Implementation: Disabled legacy Makefile ensure-pypi-release/docker-build targets and linked the sibling setup workflow. Published tools jena-0.3.22-rc1-c1cb0919375a for AMD64/ARM64. Existing tools/root execution retained. Jena API transport is packaged; legacy direct GraphDB commands are not automatically converted.
- Open: Full API startup with real accounts/data, migration and coordinated activation/update; harvester release remains separate. Preserve source snapshots because these checkouts contain uncommitted work.
- Risks/Assumptions: Ten publication/deployment tests, wheel inspection, both-architecture imports/dependency/CLI/UID checks and packaged real-Jena transport acceptance pass. Published API digest also passes on native x86_64 api.home.org. Registry multiarch indexes verified; current normal version/latest digests unchanged. Initial candidates superseded to preserve runtime UID contracts; only final c1cb0919375a candidates published. Existing GraphDB/API unchanged; owned test resources removed. No Git/PyPI publication. Evidence: oldap-setup/docs/jena-images-results.json.

### Update 2026-11-02 12:18
- Decisions: First remote test target is home.org; no remote access in this step. Use an explicitly quiesced offline bundle, preserving admin RDF and private receipts while rebuilding derived text indexes. Restore remains isolated until operator reconciliation.
- Implementation: Added packaged backup.py with five required component directories, native TDB lock exclusion, private copy/hash/fsync/manifest verification, new-target restore and generation handoff. Extended owned service fixture for backup checks; recorded instructions and sanitized evidence in oldaplib/docs/migration/jena-backup-results.json.
- Open: Actual source/media/config inventory, home.org topology and restore acceptance, real worker fencing/coordinator reconciliation, cache isolation, matching API/tools/media releases and production cutover. Handoff metadata alone is not runtime enforcement.
- Risks/Assumptions: 40 owned service/recovery checks and seven offline tests pass. Real bcrypt user/admin-role grants, complete application/admin RDF, receipts/reservations, folded text, media/config hashes and Redis AOF recovered; post-backup commit intentionally absent. Redis pending record is a synthetic marker, not an executable production command. First harness run corrected userdata accessor; successful reruns retained. No production data/service change; owned processes stopped. Existing source generation must never be reused blindly after restore.

### Update 2026-11-02 11:38
- Decisions: Jena/Fuseki is the production target; prioritize deployment and recovery readiness over marginal benchmark gains.
- Implementation: Reviewed migration/service/deployment sources and retained acceptance evidence; added ordered launch gates, acceptance criteria and next service slice to the shared cutover index; linked stable context in all three migration repositories.
- Open: Persistent service/identifier lifecycle, full restore rehearsal, actual accounts and source migration, versioned artifacts including mediahelper, production worker/write/soak acceptance and controlled cutover.
- Risks/Assumptions: Documentation/source review only; no tests rerun, services changed or production migration performed. Java probe stops admitting new transactions after 256 identifiers, uses stdin lifecycle and retains test hooks. Historical evidence is not current release acceptance; initial project scope remains to be confirmed.

### Update 2026-10-31 23:28
- Decisions: Keep project fulltext fields configurable through ontology YAML, including later project properties. Multiword queries require all words within a field.
- Implementation: Updated fulltext documentation for multiword matching and per-hop referenced-resource visibility; existing nine-field Fasnacht example passes normal CLI activation and unchanged replay.
- Open: 26 fulltext and 23 real-export checks, 46 index lifecycle checks, and 61 offline tests pass. Browser confirms 20 matches (14 media, five objects, one event) with both word orders. Production performance/analyzer acceptance and GraphDB comparison remain open.
- Risks/Assumptions: API/lib/tools offline checks: 27/13/21 passed. Internal PDF text was absent in the export and was tested with a synthetic marker only in the disposable target. Source SHA-256 unchanged; owned API/Jena/Redis and Vite stopped. No live services or public signatures changed.

### Update 2026-10-30 23:58
- Decisions: Use a fresh read-only local TriG-star export after archived gzip input was correctly refused for encoded RDF4J triple IRIs. Retain any original account header privately; never silently drop or activate accounts.
- Implementation: Added read-only exporter, private preparation/header retention, native instance extraction and real-data/API comparison in the owned fresh-model runner. Retained aggregate evidence and cutover guidance. No application API/signature change.
- Validation: Real local Fasnacht TriG-star export rehearsed on a fresh owned Jena target: 38,674 instance triples, two hasPart reversals, 11 canonical pairs, all 38,663 other triples unchanged. All 23 focused checks pass, including five parent API comparisons and a single-resource read. Source export byte-stable. Native conversion preserves 35,829 ordinary source quads and converts 2,919 annotations, with zero orphaned annotations or added memberships and successful structural round-trip. One subject link preserved; no direct archive assignments existed or were manufactured. Python compilation/whitespace pass; owned processes ended. Initial Java Dataset cleanup compile issue corrected before successful run.
- Open: Production snapshot rehearsal, actual-account/role provisioning and user-specific permission parity, binary/fulltext/cache/browser acceptance; reverse-search trace takes several seconds per request and needs performance work.
- Risks/Assumptions: Current local data, not production. Owned audit actor receives nine source role identities only in disposable admin graph; instance permissions unchanged. Old source model/lists retained privately; target uses revised YAML. No live mutation, cache flush, deployment, commit or push.

### Update 2026-10-30 23:46
- Decisions: Prove complete model provisioning on a fresh owned target before in-place cleanup or real-data cutover.
- Implementation: Added focused --fasnacht-only API acceptance and complete YAML/taxonomy CLI import, no-write replay, transactional part conversion and HTTP permission-filtered reverse lookup. Retained hashes, counts, evidence and cross-repository context. No runtime application change required.
- Validation: The actual migration YAML imports through tools/HTTP with 16 classes, 88 property declarations, 10 taxonomies and 3 external registrations. 224 operations, then zero-write replay. Canonical isPartOf reverse lookup excludes an ungranted child after transactional conversion. All 13 focused checks pass. Owned processes completed; Python compilation and whitespace checked.
- Open: Actual Fasnacht export comparison, in-place shape/restriction cleanup, fulltext activation and browser/cache acceptance. Chama relations remain separate.
- Risks/Assumptions: Fresh target and synthetic instances, not production acceptance. GraphDB connectors skipped. External registration does not imply graph content loading. Object-cache I/O suppressed; no live source/data/Redis changes, deployment, commit or push.

### Update 2026-10-30 23:37
- Decisions: Use only dcterms:isPartOf in Fasnacht models, storage and queries; replace hasPart consumers with reverse lookup rather than an inverse read field.
- Implementation: Removed hasPart fields from Place and CarnivalThing in migration YAML; isPartOf explicitly clears inverse_of. Updated model documentation.
- Validation: Complete YAML validates and both class declarations checked; existing data and live models unchanged.
- Open: Fresh target model provisioning or explicit in-place field/restriction cleanup, migrated-data acceptance and authenticated browser smoke. YAML omission does not delete existing fields; do not bypass in-use guards.
- Risks/Assumptions: Data conversion is prepared and tested only on owned fixtures; run zero-row preflight and backup before application with writers stopped. Existing source/live data and services unchanged. hasPart consumers require migration; API signatures unchanged. No commit, push or deployment.

### Update 2026-10-30 23:17
- Decisions: Store fasnacht:archiveUnit directly as archival assignment; retain schema:about for subject matter and remove their legacy inverse axiom, as agreed with the user.
- Implementation: Changed Fasnacht archiveUnit to explicit inverse_of: null, preserving its direct target and max_count 1. Updated model documentation and master context. Full ontology YAML validation and API payload deletion/no-op checks pass; all 55 ontology API tests pass.
- Open: Apply and verify the model change in an isolated migration target, inspect both axiom orientations, audit current live data and finish the separate inverse-read-field implementation. Raw append-only transfer does not remove old axioms.
- Risks/Assumptions: Local model/documentation change only; no live data/service writes, public signature changes, commit or push. Existing subject links are preserved and are not evidence of archival assignment.

### Update 2026-10-28 23:44
- Decisions: Retain GraphDB-to-Jena migration knowledge explicitly for the later system transition, as requested by the user.
- Implementation: Added a central cutover knowledge index in oldaplib and prominent links in all three repository master contexts. Records proven tools/evidence, compatibility/reasoning decisions, limits, administrative and binary/index gaps, rehearsal sequence and recovery prerequisites.
- Open: Representative source project export, controlled target provisioning/import/API comparison and remaining production cutover gates.
- Risks/Assumptions: Documentation only; checklist is future work, not production acceptance or authorization to switch systems. No runtime changes, service access, commit or push.

### Update 2026-10-28 23:16
- Decisions: Add a native RDF 1.2 graph-transfer boundary for provisioned projects; retain existing public signatures/GraphDB behavior. Require current root rights and explicitly exclude administrative identity restore. Preserve cross-graph blank nodes without Python RDF reserialization.
- Implementation: Added JenaProjectTransfer native parser/serializer and three session operations, private adapter export/import methods, explicit tools project routing and versioned gzip headers. Export replaces files atomically; import validates graph scope then appends within existing transaction ownership. Cache checked before import and cleared after commit with explicit committed-state errors. Added docs, offline tests and owned CLI/Redis acceptance.
- Validation: 154 integration checks pass (145 previous plus 9); 14 library and 17 tools tests pass. Covers four-graph RDF 1.2/language/blank-node round-trip, ordinary-user/root-revocation refusal, joined rollback, malformed/foreign/default/reserved input, and fulltext commit/rollback. Corrected initial fixture short-name datatype. Owned processes closed; whitespace checks clean.
- Open: Full administrative users/roles restore, legacy GraphDB RDF-star conversion, streaming/large projects, binary/export-job acceptance, production cache/concurrency and normal-adapter crash recovery.
- Risks/Assumptions: Jena --no-admin dumps are not complete backups; target project namespace/identities/configuration must be provisioned separately. Existing 262144-byte JSON request limit remains; server export uses memory. Import appends, so repeated blank-node payloads are not idempotent. CLI migration assumes quiesced application traffic; no production services, public signature changes, deployment, commit or push.

### Update 2026-10-28 21:26
- Decisions: Require explicit --fulltext apply and an existing project. Preflight API capability/current rights/authoritative namespace before any write; activate last with reviewed revision. Preserve default/native GraphDB behavior and direct guard.
- Implementation: Added validated state/planning helper, fulltext.json snapshots and --search-backend jena portable YAML export. Existing API helper functions gain optional keyword arguments with unchanged defaults; no existing caller changes required.
- Validation: 76 tests plus three subtests pass: zero-write 403/404/503 failures, graph mismatch, activation order, absent-state backup, unchanged no-op, no retry after uncertainty and dump/load parity. Sibling real API/Fuseki probe passes 46 checks.
- Open: Normal API Jena transport and full live ontology model/list mutation acceptance; project provisioning precedes fulltext import. Whole-dataset backups/restoration are separate.
- Risks/Assumptions: Final activation failure leaves earlier model/list transactions committed and reported. Normal GraphDB API reports 503. No service switch, data changes, commit or push.

### Update 2026-10-28 18:14
- Decisions: Keep ontology load gated until the public API authorizes and exposes managed fulltext activation.
- Implementation: Updated migration documentation/context to link the sibling service's durable configuration, rebuild and recovery implementation. Its 35-check acceptance runner consumes actual ontology fulltext-plan output.
- Open: API ADMIN_MODEL authorization and authoritative project resolution, then import/apply/dump/backup contracts.
- Risks/Assumptions: Private service maintenance credential is not public user authorization. Documentation only in this repository; existing loader guard and public CLI contracts unchanged.

### Update 2026-10-28 15:00
- Decisions: Introduce portable fulltext YAML validation/planning using the migration oldaplib validator; defer activation until a real Jena administration/rebuild contract exists.
- Implementation: Added schema, isolated namespace resolution, offline fulltext-plan CLI, pre-connection guards on API/direct imports, documented nine-field Fasnacht example including PDF text. Created local Python 3.13 venv with editable sibling oldaplib. 68 tests and three subtests passed, including existing API/connector/backup coverage.
- Open: Durable server configuration, authenticated activation, existing-data rebuild, dump/backup support, broader query and native connector parity.
- Risks/Assumptions: Plan is a review artifact, not deployable server config; root-resource ACL semantics remain those of the Jena adapter. Fulltext-bearing imports deliberately fail, even with connector skip/dry-run. No live backend, Redis or production data changed; public API/library signatures unchanged.

### Update 2026-10-25 00:55
- Decisions: Apply only approved Swisscovery schema/taxonomy/index additions through oldap-tools API transport, preserving production definitions.
- Implementation: Used published tools v0.3.21; exported model/10 taxonomies/native connector and wrote API ZIP backup. Applied exactly seven operations (four nodes, two text properties, connector extension including untagged literals). Stale process-local list export cache required graceful gunicorn HUP; final dry-run reports zero operations. Export comparison confirms only intended changes; 25,376 data triples and SHA-256 unchanged. Search control returns 229 hits, API health OK.
- Open: User performs application deployment. Published tools image still embeds oldaplib 0.7.28; rebuild for 0.7.29 consistency. No PDF data imported.
- Risks/Assumptions: Connector was rebuilt preserving existing fields/types/options. Server backup: /users/staff/gkw/rosenth/swisscovery-model-2026-10-25/before-api.zip; private local evidence in oldap-harvesters/tmp/production-model-2026-10-25.

# CODEX_LOG

### Update 2026-10-23 23:10
- Decisions: Extend the active flat ObjectTaxonomy for catalog materials absent from current categories; retain object/media distinction.
- Implementation: Added SoundRecording, ProjectedMedium, Manuscript, MixedMaterials with multilingual labels and definitions; documented the taxonomy reference in fasnacht-onto.yaml. Applied additive list loader locally after private repository backup; four node IRIs independently verified. Harvester imported/verified 59 records using these types plus existing Plakette; all 345 prior catalog records unchanged.
- Open: Deploy the four list additions before extended Swisscovery imports in production.
- Risks/Assumptions: No existing node deletion/reparenting and no new property/class; historical migration mappings remain historical. Local only.

### Update 2026-10-23 01:31
- Decisions: Keep fasnacht-onto.yaml canonical for derived PDF text; do not assert a document language.
- Implementation: Added optional single-valued xsd:string searchableText and textExtraction on ArchiveMediaObject; added archiveMediaObjectText index field and empty language range for untagged strings. Applied only these model additions locally with repository backup, rebuilt merged connector, verified 10 document-only searches.
- Open: Production model/index rollout remains pending.
- Risks/Assumptions: Version 1 extraction JSON retains unreviewed raw page text and provenance; aggregate text is normalized for search. Existing Story lead-image edits preserved.

### Update 2026-10-22 00:05
- Decisions: Widen Story.leadImage target to shared:MediaObject so library and archive objects are allowed; retain min/max count 1.
- Implementation: Updated canonical YAML and used oldap-tools API planning/backup/apply for exactly one class-target POST on local and production. Repeated planning confirms zero operations. Model backups: ../BACKUP/lead-image-model-{local,production}-20261022.zip.
- Open: Compatible frontend rollout and production lead-image identity migration are coordinated in FasnachtsPage.
- Risks/Assumptions: No other model attributes or instance data were changed by these imports; source YAML was validated. Local lead-data migration is separately backed up by the frontend tool.

### Update 2026-10-21 23:13
- Decisions: Apply the same isolated Story.referencesMedium addition to production using oldap-tools over https://api.oldap.org.
- Implementation: Previewed exactly one PUT, validated and saved the pre-write model/taxonomy ZIP, then applied that operation. Fresh planning confirms zero remaining operations and identical taxonomy exports; saved the post-update model JSON in ../BACKUP/production-story-reference-20261021-231351.
- Open: Application synchronization and bidirectional navigation remain unimplemented.
- Risks/Assumptions: Additive optional property only; no instance-data mutations requested. Backup covers the model and taxonomies, not the full repository. Production SSH was unavailable; the authenticated API workflow succeeded.

### Update 2026-10-21 23:11
- Decisions: Apply only Story.referencesMedium to the local model through the existing oldap-tools API import workflow.
- Implementation: Generated a minimal YAML import from the canonical property; previewed and applied exactly one property creation via localhost:8000. Repeated preview reports zero operations. Saved model ZIP and explicit repository before/after snapshots in ../BACKUP/local-story-reference-20261021-231107.
- Open: Save-time reference synchronization, existing-story reconciliation and archive/story navigation.
- Risks/Assumptions: RDF graph comparison confirms changes only in fasnacht onto/shacl; instance data and all other explicit graphs remain unchanged. Production was not accessed.

### Update 2026-10-21 23:07
- Decisions: Describe Story.referencesMedium as an optional multi-valued relation to shared:MediaObject for embedded media from either the library or archive.
- Implementation: Completed English, German, French and Italian labels/descriptions in fasnacht/fasnacht-onto.yaml; retained the user's target class and order. Ontology YAML schema validation passes.
- Open: Live model update, save-time reference synchronization and archive/story navigation are separate follow-up steps.
- Risks/Assumptions: Metadata-only YAML change; no live model or data writes. Omitted cardinality bounds retain 0–n semantics.

### Update 2026-09-22 23:37
- Decisions: Make operations.md the practical entry point for the API ontology workflow, with explicit transport/backup scope and recovery guidance. User confirmed all resources are visible again after the model recovery.
- Implementation: Reworked operations.md around dump/validate/preview/apply/verify, native Lucene modes, ZIP contents, partial failures, isolated restoration tests and Workbench cache freshness. Aligned README, command reference, API contracts, installation, update semantics, YAML examples, docs index and stable project context. Corrected the direct replacement command, stale connector exclusions and outdated property-removal checklist. Checked 43 relative links/anchors and shell syntax of 45 examples across nine documents; diff whitespace checks pass.
- Open: Publish matching tools/API/library releases through the normal workflow; no documentation build configuration is present in this repository.
- Risks/Assumptions: Documentation-only changes; no commands from the operational examples were executed and no runtime/data changes were made. Zero-operation planning does not imply exact taxonomy equality or completed index construction; these limits are now explicit.

### Update 2026-09-22 23:26
- Decisions: Administrative model planning/export must read GraphDB freshly after out-of-band Workbench edits; never clear all Redis databases to repair model visibility.
- Implementation: API JSON model GET and TriG download now use DataModel.read(ignore_cache=True). Two regression cases simulate deleted graphs with a stale cached model; 14 targeted API/auth/connector tests pass. Safely restarted local API. Captured complete explicit RDF before/after snapshots at /Users/rosenth/.codex/backups/oldap-fasnacht-recovery-20260922-232248; restored only fasnacht onto/shacl from the user's 23:15 API ZIP after confirming zero differences against the exported YAML. Restoration held the normal writer gate and used additive RDF import with exact graph-scope validation.
- Open: User browser acceptance; publish the API fix through normal release workflow. Workbench edits to other cached entities still require appropriate scoped invalidation.
- Risks/Assumptions: The earlier same-state roundtrip did not test external graph deletion and overstated recovery confidence. Fresh administrative reads cost additional GraphDB queries. All 27 other graph contexts are RDF-isomorphic before/after, including all 25,435 Fasnacht data triples and taxonomies. Recovered API: 16 classes; YAML replace dry-run: zero operations; Lucene: 693 entities; ArchiveObject/ArchiveMediaObject API samples read successfully. Connector configuration/index was not replaced during recovery. No global cache flush, data-graph mutation, or production change.

### Update 2026-09-22 23:06
- Decisions: Preserve complete Lucene creation options in native YAML; load remains opt-in and project-scoped. Existing shorthand and transport defaults remain supported.
- Implementation: Add native YAML configuration, lossless default dumps/--no-connectors, API create/replace planning with reviewed revisions, connector snapshots, direct export/query escaping fixes and roundtrip/conflict/compatibility tests. 126 tools tests + 8 legacy tests + 25 targeted library/API/export/auth tests passed. Live Fasnacht dump retained 16 classes, 10 taxonomies and all options of the 8-field connector; replace dry-run planned zero operations. No live connector/model writes.
- Open: Publish paired releases before use outside this local development setup; no release/version bump performed.
- Risks/Assumptions: Connector commands are not RDF transactions. Failed replacement attempts restoration but may require reindexing; administrators outside configured writer coordination must serialize changes. Installed a local, unpublished oldaplib wheel still labelled 0.7.21 in the native API Python 3.13 environment; activated with writer-gated make restart. Production unchanged.

### Update 2026-09-22 22:43
- Decisions: Default ontology dump to the existing API. Use --out-dir for YAML packages with --include-taxonomies, create missing directories and require --overwrite for conflicting export files; retain explicit direct dumps for TriG/legacy behavior.
- Implementation: Added canonical API-to-YAML serialization of project/external ontology/standalone/class metadata, relative taxonomies/<ListId>.yaml references and list class aliases. Shared validated taxonomy downloads with import planning. Downloads/schema/conflict checks precede staged per-file publication, ontology.yaml last; unrelated files remain and symlink destinations are refused. Updated CLI, documentation and context. Added export/roundtrip/file-safety tests and aligned the older credential-message test with hidden password prompting. All 127 tests across both directories and diff checks pass.
- Open: None for the requested API YAML/taxonomy export. Unsupported OWL property extensions/annotation targets fail explicitly; existing node_kind import limitations and direct-only raw TriG/Lucene export remain documented.
- Risks/Assumptions: Read-only live Fasnacht export to a temporary directory verified 16 classes, ten taxonomies and zero subsequent import-plan operations. No live data writes or changes to user model files. Per-file replacement is atomic, but refreshing an existing package is not a whole-directory transaction; avoid concurrent exports/readers while overwriting. Existing user-created API backup ZIP retained.

### Update 2026-09-22 22:34
- Decisions: Prompt for omitted OLDAP passwords at the shared connected-command boundary, with hidden terminal input; retain explicit --password for automation.
- Implementation: connection_config requires --user, prompts with hide_input=True and replaces the frozen configuration in memory. Updated help, README, connection documentation and context. Regression coverage verifies hidden input, EOF abort before connection, explicit-password bypass, and prompt-free offline validation/help; all 39 API/CLI tests and diff checks pass.
- Open: None for the password prompt.
- Risks/Assumptions: No credential persistence, API/library changes or live operations. Interactive prompting is restricted to commands that invoke connection_config.

### Update 2026-09-22 22:29
- Decisions: Keep strict pre-write backup validation; fix malformed model serialization at its OLDAPLIB source instead of bypassing validation or rewriting downloads in the client.
- Implementation: Wrap RDFLib syntax/parser failures in a concise CLI-compatible error with export line and no-writes status. Added invalid-export regression; 36 API tests pass. Corrected sibling OLDAPLIB external ontology/empty-class TriG serialization and ontology rdf:type, with three focused library tests. Built and installed an unpublished 0.7.21 wheel into the actual launchd Python 3.13 API runtime and used guarded make restart.
- Open: User may rerun the import without --dry-run; nine planned changes remain. Publish a normal new OLDAPLIB release before distributing the server-side fixes beyond this local environment.
- Risks/Assumptions: Original failure was before any import mutation or backup creation. Read-only verification against the restarted local API successfully parsed 1,524 RDF triples and created/checked a temporary 45,368-byte ZIP with all ten taxonomies; no ontology changes applied. No new API routes, production deployment or PyPI publication. Snapshot retains the previously documented recovery limitations.

### Update 2026-09-22 22:17
- Decisions: Treat YAML editor aliases and API DASH identifiers as the same value, avoiding spurious updates on every ontology import.
- Implementation: Normalize editor payloads and comparisons through the existing Editor enum; preserve null removal and reject invalid names before writes. Added regression tests for equivalent aliases, actual changes and null/invalid values; all 35 API tests and diff checks pass. Updated the API contract documentation.
- Open: Repeat the user's live dry-run; if current editor settings already match, its 33 operations should reduce to nine (one archiveUnit addition and eight order changes).
- Risks/Assumptions: The pasted dry-run does not include previous editor values, so the exact remaining count requires a fresh read. No live writes performed.

### Update 2026-09-22 22:11
- Decisions: Make ontology load an oldap-api client by default, retaining explicit --transport direct for administration. Preserve omitted class properties unless --remove-unused is supplied; respect the existing conservative class-in-use guard. No oldap-api/oldaplib changes or new dependencies.
- Implementation: Added authenticated HTTP session/refresh transport, read-only ontology and taxonomy planning, dependency-ordered class creation, YAML-to-API field translation, guarded removals, --dry-run, per-request progress/failure reporting and exclusive API ZIP snapshots. Updated direct synchronization defaults and public documentation/context. 111 tests pass across the two test directories (including 32 new API contract/failure tests and direct-removal regression); current Fasnacht YAML prepares offline with 16 classes and 10 lists; CLI help and diff checks pass.
- Open: Rehearse create/replay/extend/remove and recovery on a disposable development project against the deployed API. API graph replacement, Lucene administration and node_kind writes remain unsupported; other CLI commands retain their existing transports.
- Risks/Assumptions: API operations commit independently; no concurrent schema writers, automatic rollback or ambiguous-write retries. ZIP snapshots are API exports, not raw graph backups or project-load inputs. The existing API reports class-in-use as a specific HTTP 500 message; unknown errors stop execution. No live data changes, deployment, package publication or Git commit performed.

### Update 2026-09-13 22:48
- Decisions: Make docker-build self-sufficient when the tagged oldap-tools release has not yet been published to PyPI; only confirmed HTTP 404 authorizes automatic publication.
- Implementation: Added documented ensure-pypi-release prerequisite and stdlib helper with tag/package agreement, registry timeout/error handling, fresh temporary build artifacts, Poetry publication and bounded visibility polling. Six isolated tests and Make dry-run/diff checks pass.
- Open: Real publication/build on the user's next make docker-build; existing Poetry PyPI credentials required.
- Risks/Assumptions: No real upload, Docker build, version bump, commit or push performed during verification. Existing PyPI versions remain immutable and are reused; stale local dist files are never published.

### Update 2026-09-11 00:42
- Decisions: Require oldaplib 0.7.18 as the minimum runtime dependency for coordinated archive writes and recovery; a locally updated lock alone is insufficient for downstream package installs.
- Implementation: Updated dependency floor and refreshed lock; 72 tests pass across tests/ and test/. Restored the missing CarnivalEventTaxonomy-PrePhase2.yaml fixture from HEAD without changing the active taxonomy. Package build metadata requires oldaplib >=0.7.18,<0.8.0. Source version is 0.3.12 while the latest reachable tag is v0.3.11; align release/tag and publish PyPI before Docker build.
- Open: User Git consolidation, versioned publication and inspection of newly built Docker images before production activation.
- Risks/Assumptions: Existing unrelated work/staged deletions retained. No commit, tag, push, PyPI publication, Docker rebuild or production write. Package builds are local verification artifacts.

### Update 2026-09-03 00:04
- Decisions: Support progressive media description by separating recognisable object/event categories from the identity of a concrete linked ArchiveObject or CarnivalEvent. Keep both direct classifications optional and multi-valued.
- Implementation: Added `fasnacht:representedObjectType` and `fasnacht:representedEventType` to ArchiveMediaObject, targeting ObjectTaxonomy and CarnivalEventTaxonomy respectively, with multilingual labels and definitions that explicitly avoid asserting a concrete resource identity; updated model documentation and stable context.
- Open: Load the additive ontology update locally, expose both fields in media editing and the guided Wizard, prefill new concrete targets from direct categories, and combine direct plus linked types in public search with conflict handling.
- Risks/Assumptions: Existing data remains valid and unchanged. Direct values may become redundant or conflict with subsequently linked resources, so the application must surface rather than silently overwrite such cases.

### Update 2026-09-02 23:58
- Decisions: Model represented carnival actor/formation types as a dedicated media-content taxonomy rather than reusing the entity-oriented OrganisationTaxonomy. Keep the field optional and multi-valued.
- Implementation: Added the flat ten-node `CarnivalGroupingTaxonomy`, registered it in the Fasnacht ontology, and added the multi-valued `fasnacht:carnivalGrouping` link to ArchiveMediaObject with multilingual labels and definitions; documented its separation from named organisations, authorship, deposit, and custody.
- Open: Load the additive ontology/list update locally, then expose the new field in archive media forms, the guided Wizard, public detail/search facets, and optional OrganisationTaxonomy-based suggestions.
- Risks/Assumptions: No instance receives a grouping automatically. Suggested mappings from a named organisation must remain user-controlled, particularly for the legacy combined Artist/Business category.

### Update 2026-09-02 21:32
- Decisions: Allow archival objects, but not carnival events, to be placed directly in the archive structure. Keep placement optional and constrain each ArchiveObject to at most one ArchiveUnit.
- Implementation: Added `fasnacht:archiveUnit` to `fasnacht:ArchiveObject` with `max_count: 1`, targeting `shared:ArchiveUnit` and declared as the inverse of the existing generic `schema:about` archive relation; updated the technical model documentation and stable project context.
- Open: Load the additive ontology update locally, then extend archive placement, object creation/editing, export, and frontend workflows in a separate implementation slice.
- Risks/Assumptions: Existing ArchiveObjects remain valid because no `min_count` was introduced. No instance data is assigned automatically by this ontology-only change.

### Update 2026-08-31 22:40
- Decisions: Accept the successful digest-bound production cutover after its internal invariant checks and independently validate the immediate pre-cutover backup before declaring the data migration complete.
- Implementation: Production applied digest `a2ea33a59866a8b73695e07a8ab901ea8d9dc65c1e8c3edcc6969f4659e0b295`, changing 138 of 231 archive references. Apply verified exact flat lists, practice shapes, zero legacy/out-of-scope references, Topics removal, and unchanged counts of 88 CarnivalEvents and 30 Organisation references. The 495 KiB pre-cutover backup parses as 27,165 TriG triples across shacl/onto/lists/data and has SHA-256 `7dc8525f928acb5d7e9306ae40e02209d0e6f60d8dd58841107a152fdff522bb`.
- Open: Deploy the matching FasnachtsPage taxonomy build and smoke-test public/admin archive workflows; separately decide Organisation grouping and the 67 described yearly-event candidates.
- Risks/Assumptions: Archive editing remained frozen during apply. Aktuelles, EventAnnouncement, Story, and MediaLibraryObject resources were excluded by class and zero out-of-scope references were present. Keep the verified backup until post-deployment acceptance is complete.

### Update 2026-08-31 22:30
- Decisions: Treat a verified full production backup as a hard precondition and do not retry the failed apply until the standalone authenticated export succeeds.
- Implementation: Diagnosed the first production apply as failing in the pre-mutation raw RDF4J graph export; no backup file was created and the mutation phase was never entered. Raw graph exports now forward the configured GraphDB Basic Auth pair, reject partial credentials, report the failed graph and HTTP status, and have focused regression coverage.
- Open: Run a new standalone read-only production project dump, verify its gzip/TriG integrity and SHA-256 locally, then rerun the digest-guarded apply with a distinct new backup path.
- Risks/Assumptions: The two successful connection messages and missing backup file locate the failure after read-only plan generation but before the first migration write. No retry is authorized until backup verification passes.

### Update 2026-08-31 22:10
- Decisions: Classify the production-only archive object `Plagge` as Requisite and accept the production-only ClubHistory reference under social cohesion; retain `Launch Kooperation` as the archive CarnivalEvent evidenced by its class and ArchiveMediaObject link.
- Implementation: Added an explicit approved production decisions file with production-bound expected counts and rationale. The file is separate from the local rehearsal decisions and must be named explicitly for both connected plan and apply. Plan output and apply rejection now also name out-of-scope reference failures explicitly.
- Open: Generate the final connected production plan, review its zero-error manifest and digest, then obtain a separate apply authorization and maintenance-window confirmation.
- Risks/Assumptions: Approval covers taxonomy mapping decisions, not execution. Any production data change after the inventory changes the digest or guarded counts and forces a new review.

### Update 2026-08-31 21:55
- Decisions: Restrict the taxonomy cutover to the archive domain. Only exclusively typed ArchiveObject, CarnivalEvent, and ArchiveMediaObject resources may enter a migration action; NewsItem, EventAnnouncement, Story, MediaLibraryObject, and mixed/unknown types are protected.
- Implementation: Added class evidence to every planned action and a fail-closed `outOfScope` manifest section, digest input, readiness condition, summary count, regression test, and production-runbook boundary. The production inventory currently contains zero out-of-scope references among the three migrated taxonomies.
- Open: Resolve the production-only `Plagge` classification, approve production-specific review counts, regenerate the connected plan, and review its new digest before any write.
- Risks/Assumptions: `Launch Kooperation` is demonstrably an archive CarnivalEvent with one ArchiveMediaObject incoming link and no NewsItem, EventAnnouncement, Story, or MediaLibraryObject link in the production inventory; its editorial title alone does not determine its target event type.

### Update 2026-08-31 18:45
- Decisions: Treat Organisation taxonomy usages and CarnivalEvent resources as protected migration invariants, alongside exact flat-list contents and the two intended practice property shapes.
- Implementation: Added these values to the digest-bound plan and made apply fail after cutover if list nodes/parents, practice SHACL shapes, organisation-reference count, event-resource count, or Topics removal differ from the reviewed plan.
- Open: Regenerate the production plan after its inventory so the protected production counts are included in the approved digest.
- Risks/Assumptions: Organisation protection counts RDF references rather than distinct resources, ensuring multiple assignments on one resource cannot disappear unnoticed.

### Update 2026-08-31 18:40
- Decisions: Activate the flat Object/Event vocabularies and a separate multi-valued Practice vocabulary locally, retain stable compatible node IRIs, require digest-bound resource manifests and a complete backup, exclude Organisation and event-resource deletion, and use a narrow SHACL/OWL property cutover instead of rebuilding the in-use model.
- Implementation: Added reviewed count-guarded local decisions, dry-run/apply CLI commands, flat-list replacement, transactional reference migration/verification, practice model cutover, tests, active ontology/list sources, and the Phase-2 runbook. The local cutover changed 134 of 227 in-scope references, left 93 stable, produced 12/15/4 flat nodes, removed Topics, and verified zero legacy references, 10 practice values, 30 unchanged organisation references, and 87 unchanged events.
- Open: Generate and review a production inventory and production-specific `approved` decisions file, rehearse exact graph restoration in that environment, obtain the operator's digest/maintenance-window approval, then run the production command. Separately review the 67 described but unreferenced yearly events and resolve the grouping model.
- Risks/Assumptions: Nine generically titled local image records are an explicit Bild rehearsal assumption. A discarded generic `ontology load --mode replace` attempt exposed an OLDAPLIB SPARQL-generation failure after clearing the local model graphs; only those graphs were restored from the full backup before the narrow verified cutover. Production must use the migration command and must not use generic model replace.

### Update 2026-08-31 17:17
- Decisions: Prepare the expert-requested flat Fasnacht vocabularies additively and keep every active list and ontology reference unchanged during Phase 1. Retain compatible node IDs, model practice as a separate multi-valued draft list, keep DCMI media forms, treat `Objekt` as an ArchiveObject workflow, and block organisation migration pending expert clarification.
- Implementation: Added inactive flat Object/Event/Practice HList drafts, a complete grouped source-to-target mapping, a SELECT-only `fasnacht taxonomy-inventory` command with JSON/YAML reporting, orphan-node detection, mapping coverage/target validation, two-stage empty-year review/strict candidates with substantive evidence, focused tests, and Phase-1 documentation. The successful local run reported 119/87/21/30 references across Object/Event/Topics/Organisation, 67 empty-year review candidates, and no strict deletion candidate.
- Open: Review the completed local inventory and run the same report in production; resolve referenced review cases, approve broader/practice mappings, clarify the grouping model and `Ehrung`, and design the backed-up list-replacement cutover before any apply operation exists.
- Risks/Assumptions: Labels and translations are working drafts requiring domain review. `OrganisationTaxonomy` is intentionally untouched. The local inventory found referenced legacy nodes `CarnivalEventTaxonomy:HistorischAnderes` and `OrganisationTaxonomy:Stamm`, now explicitly mapped to review. OLDAP list-node IDs are virtual and the inventory derives them from their list-specific node IRI. The inventory never writes to OLDAP; an event candidate is only a report item and still requires human approval before deletion.

### Update 2026-08-29 00:28
- Decisions: Treat an object property targeting `oldap:Role` as an administrative reference, not an ordinary project-data link. Reuse the existing authoritative `Role.read` boundary and role cache rather than adding a StagingArea-specific exception.
- Implementation: Routed `shared:stagingDefaultRole` and every future `oldap:Role`-targeting property through administrative role resolution; retained normal project visibility/type checks for all other object links; added positive and missing-role regressions; and documented the YAML preflight contract. All 17 focused data-import and batch tests pass, Python compilation is clean, and no GraphDB-backed test was run.
- Open: Rerun the five-resource Chama staging dry-run, then apply and verify idempotency only after a clean preflight.
- Risks/Assumptions: OLDAP roles remain instances of the exact administrative class `oldap:Role`; the special resolution intentionally does not apply to unrelated project resources. This change is backward-compatible and performs no writes during preflight.

### Update 2026-08-27 23:46
- Decisions: Treat `to_class` changes as ordinary supported ontology updates; keep the fix in generic `oldap-tools` synchronization rather than adding a Chama-specific workaround or requiring destructive model replacement.
- Implementation: Normalized the OLDAP `sh:class`/`sh:in` fragments to their `toClass`/`inSet` constructor keys during property synchronization and ontology dumping. Added regressions proving `chama:Agent` is replaced by `chama:Person` and dumps use canonical `to_class`; documented the update behavior. Seven unittest cases, Python compilation, and Chama ontology validation pass.
- Open: Rerun the backed-up Chama ontology update with this working tree, then verify GraphDB reports `chama:Person` and refresh the SALSAH Story creation form.
- Risks/Assumptions: The failed earlier update left live `sh:class chama:Agent` unchanged, as confirmed directly in GraphDB. The correction is generic and backward-compatible, but must be rerun once to repair that live value.

### Update 2026-08-27 14:14
- Decisions: Interpret omitted or empty instance `permissions` as delegation to OLDAPLIB's authenticated-user default roles, not as an explicit empty `oldap:attachedToRole` assertion. Verify roles on resumable reruns only when YAML declared them.
- Implementation: Stopped passing empty permission mappings into dynamic resource constructors, made existing-resource role comparison conditional on declared permissions, documented the optional-field semantics, and added a regression covering construction plus resumable verification. All 47 unit tests and Python compilation pass.
- Open: Rerun the interrupted Chama map batch; the first three resources should verify as existing while the digital representation and map work continue from actual OLDAP state.
- Risks/Assumptions: An authenticated user with no default roles can create a resource without YAML-declared roles only if OLDAPLIB supports that state; normal deployments should configure intentional default roles or declare permissions explicitly. Omitted permissions deliberately do not constrain later permission changes.

### Update 2026-08-26 23:59
- Decisions: Treat object-property IRIs fixed by `sh:in` as ontology-controlled named individuals, not ordinary permission-readable project resources; retain full existence/type checks for every unconstrained resource link.
- Implementation: Corrected data preflight for combined `sh:class`/`sh:in` properties such as `shared:archiveLevel`, added a focused regression and documentation, updated the Poetry lock from OLDAPlib 0.7.10 to 0.7.15, and prepared oldap-tools 0.3.12.
- Open: Repeat the live Chama five-resource archive preflight, then apply/rerun and perform the separate cycle-safe Lobato Item move.
- Risks/Assumptions: Dynamic OLDAP instance construction remains authoritative for membership in the allowed-value set. The bypass applies only to the exact configured `sh:in` values; arbitrary links still require visibility and target-class verification.

### Update 2026-08-25 14:31
- Decisions: Reserve a later import extension for an explicit destination consisting of an already user-created StagingArea and selected existing StagingFolder. Do not infer or silently create staging containers during data/media import.
- Implementation: Recorded the future staging-target requirement in the stable project roadmap; no code or YAML schema was changed.
- Open: When implementing the slice, design the YAML block and validate existence, folder membership in the selected area, visibility, permissions, and retry semantics before writes.
- Risks/Assumptions: Exact field names and the transition from staging to catalogue remain deliberately undecided until the workflow is implemented and tested incrementally.

### Update 2026-08-25 12:24
- Decisions: Treat RDF resource identity as independent of mutable or repeatable descriptive facts. Preserve explicit institutional IRIs; otherwise mint a UUID-based project-local name once during offline preparation. Make the prepared document—not a title, filename, path, checksum, or a fresh rerun—the durable identity authority.
- Implementation: Added repeated `iri: auto` source placeholders, the text-preserving and atomic `data prepare` command, strict unresolved-identity guards on import/batch/media operations, distinct media asset IDs derived from the prepared resource names, same-filename regression coverage for two different binaries, CLI help, and complete format/command/context documentation.
- Open: Exercise a prepared two-file same-filename document in a future live batch when suitable duplicate source filenames are available; consider export/import round-trip conventions separately.
- Risks/Assumptions: References cannot target an unnamed `auto` resource until preparation has minted its name, so linked new records either need explicit IRIs or links added to the prepared file. The prepared file must be retained; regenerating it would create different identities.

### Update 2026-08-25 00:47
- Decisions: Treat owner inspection in SALSAH as the final acceptance gate for the first real batch vertical slice.
- Implementation: Recorded successful visual and semantic review of `IMG_1508`, `IMG_1521`, and `IMG_0171`: IIIF images render, complete metadata is present, and all expected links navigate correctly.
- Open: Choose the next bounded slice from additional Chama data, external-reference ingest, or evidence-driven generic UI refinement.
- Risks/Assumptions: No defect was found in this slice; broader asset types and larger batches remain separate tests.

### Update 2026-08-25 00:44
- Decisions: Accept actual OLDAP and media-server state as conclusive proof of batch completion and idempotence; retain the generated reports as audit evidence rather than resume authority.
- Implementation: Recorded the successful live dry-run, nine-resource apply, three HEIC attachments, and identical second apply for `chama-photographs-batch-01.yaml`. The rerun returned `metadata=existing_verified` for all nine resources and `media=existing_verified` for `IMG_1508`, `IMG_1521`, and `IMG_0171`, with no duplicate creation or upload.
- Open: Inspect the three new photographs and their KnowledgeContribution relationships in SALSAH, then decide the next bounded metadata or UI increment.
- Risks/Assumptions: Live CLI output confirms state verification; visual SALSAH inspection remains the next independent presentation check.

### Update 2026-08-25 00:38
- Decisions: Make the first live Chama batch a meaningful vertical slice rather than three isolated files: include reusable capture places, locomotive 489, and one complete KnowledgeContribution per owner annotation. Preserve the corrected Foster's filename `IMG_0171`, not the originally mistyped `IMG_1771`.
- Implementation: Added `examples/data/chama-photographs-batch-01.yaml` with nine dependency-ordered resources: Chama engine house, Chama Main Street, locomotive 489, `IMG_1508`, `IMG_1521`, `IMG_0171`, and their three contributions. Recorded titles, normalized descriptions, dates, creators, capture places, depiction links, permissions, rights notes, provenance, original annotations, uncertainties, normalization notes, local media instructions, and verified SHA-256 values. Added regression validation and documentation/context links.
- Open: Run the live batch dry-run with a report, review all nine ontology-aware plans, then apply. Rerun apply afterward to confirm every metadata and media phase reports `existing_verified`.
- Risks/Assumptions: The engine-house and Main Street place descriptions and locomotive 489 classification derive from the owner's supplied Chama knowledge. Historical hotel claims remain attributed in KnowledgeContribution uncertainty notes. The Foster's photograph retains a depicted-person review note for broader publication.

### Update 2026-08-25 00:29
- Decisions: Add multi-resource import as a resumable, sequential create-only workflow rather than an artificial all-or-nothing transaction. Preflight the complete document before writing, stop at the first operational failure, and use actual OLDAP/media state—not a local report—as resume authority.
- Implementation: Added `data import --batch` for dry-run and apply; exact verification of matching existing classes, YAML-declared properties, and role permissions; allowance for server-managed properties and the legitimate `custom` to `iiif` protocol transition; sequential metadata/media processing; first-failure stop with `not_started` remainder; JSON/YAML audit reports; CLI output; tests; and complete documentation.
- Open: Build a representative multi-image Chama YAML, run batch dry-run and apply against the live services, then rerun it to verify recovery/idempotence with real OLDAP and IIIF data.
- Risks/Assumptions: Batch order is significant and serves as the conservative dependency order; preflight rejects forward references to other new in-document resources. The workflow never edits an existing resource: mismatches fail preflight. A hidden existing IRI can still surface only when create commits. Report-write failure cannot undo a completed import; current OLDAP/media state remains authoritative.

### Update 2026-08-25 00:13
- Decisions: Keep media source, handling, and ingest profile independent; keep binaries outside YAML; enable only the fully supported local `image-iiif` copy profile while reserving stable names for future preservation, audio, video, and document workflows. Treat RDF creation and media attachment as separate recoverable service transactions.
- Implementation: Added strict `media` parsing for local files, direct URLs, IIIF Image services, and IIIF manifests; relative-path and streaming SHA-256 preflight; automatic local image ingest after one-resource create; API authentication, media-server attach mode, OLDAP delivery-field and IIIF verification; idempotent `data media-attach`; API/media CLI origins; the IMG_1520 file reference; focused tests; and complete YAML/command/connection documentation.
- Open: Run `data media-attach --dry-run` and `--apply` for the existing `chama:IMG_1520`, then inspect the IIIF image in SALSAH. Implement reserved profiles and URL-copy only with complete media-server contracts.
- Risks/Assumptions: `image-iiif` derives its default asset ID from the resource local name and uses media storage path `catalogue`. External `reference` instructions do not transfer or probe remote content; their canonical delivery facts remain explicit RDF properties. If media attachment fails after RDF creation, the resource remains and the CLI directs the operator to the idempotent recovery command.

### Update 2026-08-24 23:56
- Decisions: Make the first instance-data write path strictly create-only and limit each apply execution to exactly one resource. Do not offer generic multi-resource rollback because independent oldaplib transactions and structured `oldap:Dating` helper nodes would make compensating deletion incomplete.
- Implementation: Enabled `data import --apply`, retained dry-run as the default, repeated the complete live preflight immediately before OLDAP's transactional create, rejected multi-resource apply before writes, added explicit execution results and CLI reporting, expanded tests, and documented that metadata apply does not import media binaries.
- Open: Inspect the resulting `chama:IMG_1520` resource in SALSAH and attach the HEIC binary/IIIF service separately. Design multi-resource apply only with an explicit atomic transaction strategy.
- Risks/Assumptions: The apply path relies on `ResourceInstance.create()` for the final atomic collision and permission checks. The authenticated live apply created `chama:IMG_1520` with 13 properties and two typed references; it did not import or attach a media binary.

### Update 2026-08-24 23:47
- Decisions: Keep version-1 instance import strictly create-only and read-only; delegate ontology constraints to oldaplib's dynamic resource classes instead of duplicating SHACL/model rules in oldap-tools, and reject `--apply` explicitly.
- Implementation: Added `data import --dry-run` with live project/class/property resolution, inherited constraint and cardinality validation, typed link and forward-reference checks, role lookup, `ADMIN_CREATE` verification, visible collision detection, concise plans, full documentation, and focused orchestration/error tests.
- Open: Decide whether the next increment should add a reviewed create-only apply mode or first exercise the format with more multi-resource Chama data.
- Risks/Assumptions: A resource hidden from the authenticated user is indistinguishable from a missing resource during read-only checks, so a later create could still discover a hidden IRI collision. The authenticated `IMG_1520` live preflight passed against the Chama project with 13 properties and two typed references; no data was written.

### Update 2026-08-24 23:36
- Decisions: Introduce a small, project-neutral, versioned instance-data interchange format before implementing imports; keep literals and IRI references explicit, keep every property value as a list, and make all purely local validators credential-free.
- Implementation: Added version-1 YAML/JSON parsing and structural validation, duplicate-key and ambiguity checks, the offline `data validate` command, a complete `IMG_1520` Chama example, command/format documentation, centralized credential enforcement for connected commands, and focused YAML, JSON, CLI, and regression tests.
- Open: Add ontology-aware `data import --dry-run` preflight that resolves the live project model, properties, cardinalities, references, roles, and create/conflict status before any write mode is considered.
- Risks/Assumptions: Version-1 local validation does not prove that a project, class, property, role, or linked resource exists; ontology-dependent values such as `oldap:Dating` shorthand are deferred to the future preflight. No OLDAP/GraphDB data was written and `IMG_1520` was not imported.

### Update 2026-08-10 21:35
- Decisions: Retain the existing archive CLI surface and dry-run default while moving every reusable archive YAML concern to oldaplib.
- Implementation: Replaced the former combined parser/importer with a thin connection adapter, removed the duplicate archive Yamale schema, retained a documented `read_archive_yaml` transition adapter, updated documentation/context, and added three focused CLI/centralization tests.
- Open: Exercise the adapter against a running development GraphDB after downstream installation of the working oldaplib version.
- Risks/Assumptions: Repository tests use the sibling oldaplib through `PYTHONPATH` until a future release; no release, commit, push, deployment, or GraphDB write was performed.

### Update 2026-08-03 12:07
- Decisions: Use recursive project-neutral YAML as the canonical manual archive-tree format; allow multiple roots and additive attachment below an explicit existing parent while keeping version 1 strictly create-only and dry-run by default.
- Implementation: Added the bundled Yamale schema, semantic parser/normalizer, stable project-IRI mapping, collision and parent preflight, parent-first creation with best-effort rollback, `archive validate` and `archive load` commands, unit tests, a two-fonds example, and complete format/command documentation.
- Open: Run `archive load --apply` against a running development GraphDB and inspect the created role assignments and tree in FasnachtsPage; design the Staging-to-YAML generator as a separate follow-up.
- Risks/Assumptions: The local GraphDB dry-run could not complete because port 7200 was not running. Version 1 deliberately relies on the authenticated user's normal default OLDAP roles and does not update, merge, move, or delete any existing archive unit.

### Update 2026-07-31 23:26
- Decisions: Provide the existing-StagingArea backfill as an idempotent OLDAP CLI operation rather than raw SQL/SPARQL, and make dry-run the safe default.
- Implementation: Added `staging ensure-mobile-folder` with explicit-area or all-area selection, hierarchy/duplicate validation, `DATA_VIEW` assignment for the StagingArea default role, focused plan tests, and concise CLI reporting.
- Open: Run the command against the test GraphDB with its concrete StagingArea IRI, inspect the dry-run output, and rerun with `--apply`.
- Risks/Assumptions: Live GraphDB execution was not performed because no credentials or target IRI were supplied; local unit tests and CLI help validation pass.

### Update 2026-07-26 23:54
- Decisions: Stabilize the Fasnacht wizard's ontology package around independent ArchiveMediaObjects, multi-valued direct topics and associated organisations, Agent-based creators, optional representation roles, original-content dating, and optional StagingArea default rights with CC BY-ND as the initial instance value.
- Implementation: Activated the replacement ObjectTaxonomy wording, sharpened four topic labels without changing their IDs, added ArchiveMediaObject `dcterms:subject` and `fasnacht:associatedOrganisation`, clarified optional target links and creator/dating descriptions, and added optional `fasnacht:defaultRights` to StagingArea. Updated the ObjectTaxonomy migration document with verified IRI construction and the list-replacement constraint.
- Open: Reload the revised ontology after this change, populate existing StagingAreas with `L-CreativeCommons:CC_BY-ND`, verify the replacement ObjectTaxonomy state and all object-type references in GraphDB, and decide the final Rädäbäng type.
- Risks/Assumptions: The current loader cannot move existing list nodes during merge, and ontology `--mode replace` does not replace lists; the ObjectTaxonomy hierarchy therefore requires an explicit backed-up list replacement. No GraphDB data or deployment was changed in this step.

### Update 2026-07-23 12:10
- Decisions: Keep the existing `CarnivalTopicsTaxonomy` list identifier while drafting a replacement in a separate, inactive file; model shared archive facets as themes, practices, and cultural expressions instead of duplicating organisation, object, event, or media types.
- Implementation: Added `fasnacht/CarnivalTopicsTaxonomyNew.yaml` with seven extensible top-level domains, 41 child topics, and English, German, French, and Italian labels and definitions throughout; left the current taxonomy and ontology reference unchanged.
- Open: Review the vocabulary against representative photographs, agree stable node IDs and scope notes, then decide whether to point `fasnacht-onto.yaml` at the new file and migrate or remove test references.
- Risks/Assumptions: The draft is syntactically valid and fully multilingual, but its cultural terminology and translations still require domain review before production use.

### Update 2026-07-16 12:27
- Decisions: Treat external ontology definitions as required YAML roundtrip metadata while leaving deprecated standalone-property behavior unchanged.
- Implementation: Added canonical serialization of external ontology namespaces, labels, comments, and proposed class/property names to `ontology dump`; verified that `ontology load` consumes the emitted fields; added focused unit and integrated YAML-export tests and documented the behavior.
- Open: Run a live dump/load roundtrip against GraphDB to confirm the exported Fasnacht `foaf` reference in the deployment environment.
- Risks/Assumptions: Update mode remains patch-oriented and does not delete external ontologies omitted from YAML; replace mode recreates exactly those present in YAML.

### Update 2026-07-15 21:54
- Decisions: Keep the administrative CLI on direct GraphDB authentication and prevent JWT signing secrets from being distributed to CLI installations.
- Implementation: Added a shared connection factory using `issue_access_token=False`, migrated all command connection sites, raised the `oldaplib` requirement to 0.7.1, added focused factory tests, and documented the authentication boundary and migration plan.
- Open: Publish `oldaplib 0.7.1`, resolve the lockfile against that release, and run representative live read/write commands in the deployment environment.
- Risks/Assumptions: The direct mode depends on the new `oldaplib.Connection` option and intentionally leaves `Connection.token` unset.

### Update 2026-06-05 23:51
- Decisions: Make ontology update attribute comparison tolerate missing OLDAP attributes instead of relying on oldaplib value-object comparison against `None`.
- Implementation: Added `_values_equal()` and routed `_set_attr()` through it so `LangString` and similar values are only compared after explicit `None` handling.
- Open: Rerun the live `ontology load` command against GraphDB to confirm the next update phase completes in the user's repository state.
- Risks/Assumptions: Local verification covers the failing comparison path; the live update may expose further model-specific issues after this first crash is removed.

### Update 2026-05-26 22:21
- Decisions: Include `fasnacht:CarnivalEvent` in the Fasnacht archive Lucene connector so public full-text search covers event descriptions and titles.
- Implementation: Added `fasnacht:CarnivalEvent` to `fasnacht_archive.types` in `fasnacht/fasnacht-onto.yaml`; existing archive title fields already use `schema:name`.
- Open: Recreate or reload the GraphDB Lucene connector and verify public archive search against event descriptions such as "Nationalismus".
- Risks/Assumptions: Assumes the OLDAP connector generator maps this YAML type list directly to the GraphDB Lucene `types` array.

### Update 2026-05-26 18:12
- Decisions: Made project dump bypass Redis object-cache reads for admin objects because cached serialized OLDAP objects can outlive oldaplib object-layout changes.
- Implementation: Added a `dump_project` docstring and passed `ignore_cache=True` to `Project.read`, `User.read`, and `Role.read` during project export.
- Open: VM should either use a rebuilt `oldap-tools` image containing this change or clear Redis as an immediate workaround.
- Risks/Assumptions: Live GraphDB dump was not run locally; verification covered imports and Python compilation only.

### Update 2026-05-26 18:05
- Decisions: Kept the oldaplib upgrade scoped to dependency metadata and environment synchronization; no oldap-tools source API changes were required by the checked import and validation paths.
- Implementation: Verified `pyproject.toml` and `poetry.lock` target `oldaplib 0.6.11`, ran `poetry install` to update the local virtual environment from `0.5.2` to `0.6.11`, and checked imports, CLI startup, Python compilation, and Fasnacht ontology YAML validation.
- Open: GraphDB-backed commands (`project`, `lists`, `ontology load/dump`, `system`) still need live integration testing against a running repository.
- Risks/Assumptions: Local checks cover static/import and schema-validation compatibility only; runtime OLDAP semantic changes may surface only during live GraphDB operations.

### Update 2026-05-13 20:59
- Decisions: Added the required repository context files before changing project documentation.
- Implementation: Created `codex.md` as stable project context and initialized this technical work log.
- Open: Fasnacht object documentation still needs to be added and linked.
- Risks/Assumptions: Project context is intentionally concise and should be expanded only for strategic repository changes.

### Update 2026-05-13 21:00
- Decisions: Kept `fasnachts-onto.md` as the concise technical overview and added separate layperson-oriented object pages under `fasnacht/objekte/`.
- Implementation: Added one Markdown page per documented Fasnacht class, linked them from `fasnachts-onto.md`, and emphasized why `ArchiveObject` and `ArchiveMediaObject` must remain separate.
- Open: No model/YAML changes were made; future ontology changes should update both the concise and object-level documentation where relevant.
- Risks/Assumptions: The documentation treats `schema:NewsArticle` as a technical base class and directs normal editorial use to `NewsItem`.

### Update 2026-05-13 21:01
- Decisions: Clarified that `FasnachtUser.memberOfOrganisation` currently points to the organisation taxonomy, not to a concrete organisation resource.
- Implementation: Adjusted the `FasnachtUser` and `Organisation` layperson pages to avoid overstating the current model relationship.
- Open: None.
- Risks/Assumptions: If the user model later needs a direct link to `fasnacht:Organisation`, both YAML and documentation should be updated together.

### Update 2026-05-14 00:49
- Decisions: Kept the Fasnacht ontology changes minimal and corrected only inconsistent references introduced by the new CarnivalThing/Event structure.
- Implementation: Added the missing target class for `fasnacht:eventLocation`, made `fasnacht:currentLocation` a subproperty of the existing `fasnacht:location`, and updated Lucene archive title fields to use inherited `schema:name`.
- Open: A live ontology load against GraphDB should still be rerun with the user’s credentials/environment.
- Risks/Assumptions: The YAML validator cannot catch all OLDAP semantic issues; the fixes are based on local schema checks and static ontology consistency checks.

### Update 2026-05-18 02:20
- Decisions: Converted Fasnacht object documentation links to Pandoc-friendly global section IDs so separate Markdown files can be merged into one document.
- Implementation: Added explicit `{#sec:...}` IDs to object documentation headings, replaced file-based Markdown links with anchor links, updated the `fasnachts-onto.md` object link list, and added a recommended Pandoc merge order.
- Open: None.
- Risks/Assumptions: Internal links assume the object documentation files are included in the same Pandoc document as the anchor targets.
