# oldap-tools 1.2.6

This patch aligns the direct-library CLI with oldaplib 1.2.9. The public dependency
is `>=1.2.9,<2.0.0`; the portable Poetry lock selects 1.2.9. HTTP imports use the
library installed by their API server and must be deployed with the matching API.
No YAML format, import semantics or CLI behavior changes are introduced here.

The complete source suite passes 201 tests and seven subtests, including isolated
RDFLib and disposable native Jena round trips. Existing development/service Python
environments are not modified. Build and publication evidence is retained in
`docs/release-1.2.6-results.json`; images are built locally without registry push
or deployment. Use the current frozen Jena build workflow, not the legacy Make
Docker target. Stable/latest registry tags remain unchanged.
