# oldap-tools 1.2.7

Release 1.2.7 requires oldaplib >=1.2.11,<2.0.0, with the lock selecting 1.2.11 and other dependencies unchanged. The Fasnacht ArchiveObject material classification is optional (explicit min_count=0); its maximum and taxonomy target remain unchanged. Direct and HTTP YAML imports preserve this explicit zero and yield an empty replay plan. Source verification: 130 offline unittest cases pass, including 58 ontology API cases. Live activation applies only the minimal reviewed property delta with a before-state backup; do not replay the complete ontology. Package and immutable image publication are coordinated separately from Home activation.

Git source/tag, Poetry-built PyPI wheel/sdist and immutable AMD64/ARM64 images
are published. Each installed image passed 193 pytest cases and 7 subtests. Home is active and verified with the
minimal model delta and private KIMnet runner/pin update. The final image plan
reports no configuration changes. No import or schedule was started; Home KIMnet
remains preview-only. Immutable
artifacts, checks and rollback paths are in [release evidence](release-1.2.7-results.json).

Production activation on 2026-12-08 is recorded in the [coordinated deployment receipt](../../oldap-setup/docs/production-kimnet-deployment-20261208.json). Production has pulled and verified the accepted 1.2.7 image with library 1.2.11 for on-demand use. No persistent tools service or selector was created. The accepted API loader applied exactly one minCount=0 operation after a validated ZIP backup; full model readback preserved maximum one/taxonomy and replay planned zero operations. Java Jena 1.2.9 and Redis were unchanged. The KIMnet timer remained stopped at deployment handoff; metadata reconciliation and timer resumption are separate follow-on work and are not claimed by this receipt.
