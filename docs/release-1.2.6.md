# oldap-tools 1.2.6

This patch aligns the direct-library CLI with oldaplib 1.2.9. The public dependency
is `>=1.2.9,<2.0.0`; the portable Poetry lock selects 1.2.9. HTTP imports use the
library installed by their API server and must be deployed with the matching API.
No YAML format, import semantics or CLI behavior changes are introduced here.

The complete source suite passes 201 tests and seven subtests, including isolated
RDFLib and disposable native Jena round trips. Existing development/service Python
environments are not modified. Build and publication evidence is retained in
`docs/release-1.2.6-results.json`; accepted AMD64/ARM64 images and their multiarch version
index are published. Home now selects the pinned image for on-demand tools.
Production has pulled it and verified tools/library versions plus the native CLI
offline; no persistent service or production tools selector was installed. Use the current frozen Jena build workflow, not the legacy Make
Docker target. Stable/latest registry tags remain unchanged.

## Publication and image evidence

Both wheel and sdist are published on PyPI; downloaded bytes match the accepted
artifact hashes. Main and the exact source tag `v1.2.6` are pushed.
Both unmodified standard images passed 191 installed tests and seven subtests
with networking disabled, plus version, dependency, user and offline batch-data
validation checks. The source-only integration module is skipped in images;
its ten cases passed separately in the 201-test source suite. ARM64 is native;
AMD64 runs under emulation. The version index is published; per-target activation evidence is in the receipt.

The frozen bundle uses the current `oldap-setup/scripts/jena-images.py` final
workflow with a tools-only component and unchanged third-party lock constraints.
It rebuilds allowlisted source wheels, pins exact library versions and records
source/context hashes; these image-wheel hashes are distinct from the public
PyPI artifacts. The accepted local image IDs, public artifact URLs and durable
bundle path are in the [receipt](release-1.2.6-results.json). The receipt now also records the published registry digests. Latest and previous
release version/platform tags were verified unchanged.
