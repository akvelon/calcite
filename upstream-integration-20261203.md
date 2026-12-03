# PR #5427 integration — 2026-12-03

PR #5427 now uses `263791b41aaa4f508a91b0362f5942033e3fe3f1` on current main. The previous head
`a8f82baa570d8e4e653c7c4e1fadf5d2385042ec` is preserved on
`feature/calcite-geography-core-before-independent-20261203`.

The new commit's source files are identical to the tested independent experiment
`4e65a2f2e57aff0086673d431b98b2761490e32a`. The only tree difference is removal of the fork-only report from the
upstream code diff. The experiment's existing evidence ZIP remains an accurate
record of the full build, static compilation and Flink/Parquet tests.

Fresh verification on the exact upstream commit: 55 GEOGRAPHY cases plus one
commit-log lint case pass; RAT passes from cache. See the adjacent log and JSON.
Commands: `.\gradlew.bat --no-parallel --max-workers=2 --console=plain :core:test --tests '*Geography*' --tests 'org.apache.calcite.test.LintTest.testLintLog' :server:test --tests '*Geography*' rat`.

MAP SQL-text round trips remain deferred to CALCITE-7980. Both aggregate Javadoc
failures remain reproducible on pristine main; no #5453 workaround is included.
Remote CI results are separate from these local results.
