<!--
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements. See the NOTICE file
distributed with this work for additional information
regarding copyright ownership. The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License. You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied. See the License for the
specific language governing permissions and limitations
under the License.
-->

# Independent GEOGRAPHY experiment — 2026-12-02

This fork experiment separates [GEOGRAPHY PR #5427](https://github.com/apache/calcite/pull/5427)
from [MAP PR #5452 / CALCITE-7980](https://github.com/apache/calcite/pull/5452)
and [aggregate Javadoc PR #5453 / CALCITE-7971](https://github.com/apache/calcite/pull/5453).
It does not update those PR branches.

## Scope decision

MAP type identity, nested leaves, derivation and in-memory type-spec conversion
remain covered. The initial contribution defers **MAP SQL-text generation and
reparsing with entry nullability** to CALCITE-7980. This changes the original G06
MAP SQL round-trip acceptance scope; it is not evidence that that requirement
passes without #5452. Scalar, ARRAY, ROW and UNION ALL SQL round trips remain
covered. The SQL reference documents the MAP limitation.

The generic MAP grammar/rendering changes are removed. The only change to
`SqlMapTypeNameSpec` versus main is the GEOGRAPHY hash-key validation guard.
The legacy three-argument constructor remains. The planner preservation test
also checks a constructed MAP with a non-null GEOGRAPHY value and retains the
existing nullable MAP checks.

`build.gradle.kts` and the SQL logic-test package Javadoc are identical to main.
No aggregate source-selection, Jandex dependency or annotation-deduplication
workaround from #5453 is included.

## Revisions and environment

* Calcite base: Apache main `d6c81d757a8fcec3ea4ac4e0b51e437ee6ae1683`.
* GEOGRAPHY input: `a8f82baa570d8e4e653c7c4e1fadf5d2385042ec`.
* Experiment: `feature/calcite-geography-independent`.
* Flink base: `0d40b791f41d9c820a79473672443d4be4ff3ec2`, the existing
  [internal integration PR #25](https://github.com/akvelon/flink/pull/25).
* Flink experiment: `feature/calcite-geography-independent-validation`.
* Flink retains Calcite 1.41.0 with bounded copied overrides. This is not a
  replacement of Flink's dependency with a newly built Calcite main JAR.
* Windows local checkout; Java 17 for Calcite, Java 21 for Flink; repository
  Gradle/Maven wrappers.

## Evidence

| Stage | Result | Meaning |
| --- | --- | --- |
| Remove only Javadoc prerequisite | 55/55 focused cases pass | GEOGRAPHY tests do not require #5453 |
| Remove both prerequisites, original tests | 54/55 pass; one failure | Existing MAP SQL round-trip requirement depends on #5452 |
| Apply approved MAP SQL-text scope deferral | 55/55 focused cases pass in the full regression run | Includes stronger non-null MAP metadata assertion |
| Full Calcite build and module Javadocs | Pass, 22m50s | 23,634 discovered cases; 22,881 executed, 753 skipped; zero failures/errors |
| Error Prone / NullAway, `classes jmhClasses` | Pass, 2m58s | Separate CI-scoped compilation, with warnings/notes |
| Aggregate Javadocs on pristine main | Both fail | Duplicate package annotations inherited from main |
| Flink focused reactor | 75 pass; no failures/errors/skips | Type bridge, value/type tests, four Parquet tests |
| Flink source-class/runtime probe | Four queries pass | Current copied classes loaded; only 3-argument MAP constructor |

The original failure is `SqlValidatorTest.testGeographySqlRoundTrip`: Calcite's
legacy MAP grammar rejects `NOT NULL` in a MAP value declaration. A separate
probe confirms emitted nullable MAP declarations also fail reparsing; an
ordinary integer MAP control loses type in SQL generation. These are retained
as diagnostic results, not converted to passing assertions.

Both `javadocAggregate` and `javadocAggregateIncludingTests` fail on a clean,
detached main worktree at the base revision. Duplicate `@NullMarked`
declarations are reported for the testkit SQL parser and util packages. No
GEOGRAPHY source is needed to reproduce those failures. Aggregate Javadoc is
therefore still a known upstream build issue, independently tracked by #5453;
this experiment does not claim that every possible build task is green.

### Flink and Parquet coverage

| Test | Cases |
| --- | ---: |
| `FlinkTypeFactoryTest` | 44 |
| `BinaryGeographyDataTest` | 25 |
| `GeographyTypeTest` | 2 |
| Selected `ParquetRowDataWriterTest` methods | 4 |

The Parquet methods are `testGeographyType`,
`testGeographyFilesystemSqlRoundTrip`, `testGeographyAccessors` and
`testNestedGeographyType`. The accessor test passes **19 fixture rows** through
Parquet source → Flink SQL → Parquet sink → readback, checking both accessors,
NULL, empty/non-empty values, all seven supported shapes, collections of empty
members and unchanged WKB bytes. The other SQL round trip checks two real rows,
CASE/typed NULL and nested ARRAY values. These counts are separate: 19 fixture
rows are not 19 additional test methods.

The runtime probe loads `SqlMapTypeNameSpec` and `SqlTypeUtil` from the current
planner `target/classes`, confirms only the three-argument constructor, and
executes typed scalar NULL, nullable/non-null-valued MAP NULL declarations and
both accessors on NULL. Flink's own extended SQL grammar accepts the tested
MAP declarations; this does not establish Calcite generic MAP SQL round trips.

### Commands

```powershell
# Calcite full regression and per-module Javadoc
.\gradlew.bat --no-parallel --max-workers=2 --console=plain --continue build javadoc

# Separate CI-scoped static compilation
.\gradlew.bat --no-parallel --max-workers=2 --console=plain -PenableErrorprone classes jmhClasses

# Pristine main worktree: inherited aggregate Javadoc issue
.\gradlew.bat --no-parallel --max-workers=2 --console=plain --continue javadocAggregate javadocAggregateIncludingTests

# Flink (JAVA_HOME points to JDK 21)
.\mvnw.cmd --offline -pl flink-table/flink-table-planner -Djdk21 -Pjava21-target spotless:apply
.\mvnw.cmd --offline -pl flink-table/flink-table-planner,flink-formats/flink-parquet -am '-Djdk21' '-Pjava21-target,intellij' '-Drat.skip=true' '-Dtest=FlinkTypeFactoryTest,BinaryGeographyDataTest,GeographyTypeTest,ParquetRowDataWriterTest#testGeography*+testNestedGeographyType' '-Dsurefire.failIfNoSpecifiedTests=false' test
```

The focused Flink reactor includes its configured formatting and Checkstyle
checks; RAT is explicitly skipped. No full Flink `clean verify` claim is made.

## Artifacts and limits

Local Calcite evidence is under `build/independent-geography-20261202`:
`calcite-without-javadoc.log`, `calcite-without-both.log`, archived JUnit XML
for both stages, `calcite-final-build.log`, `main-javadoc.log`,
`map-boundary-probe.json`, `results.json` and the diagnostic source/init script.
The full build includes the configured style, RAT, bytecode and forbidden-API
checks. Cached and up-to-date tasks are reported as such in the log; this was
not a clean build. Module Javadocs pass with warnings.
The first failure is preserved even though the approved final scope passes.

Flink logs and runtime-probe JSON are under
`target/independent-geography-20261202-*`; JUnit XML remains in the respective
module `target/surefire-reports` directories. The copy inventory records the
two adapted MAP-related overrides without relabeling the entire backport as
new Calcite main sources.

No Iceberg/BigQuery, SQL Gateway, compiled-plan restoration, checkpoint/state
recovery or network compatibility tests were rerun for this experiment. Earlier
G11 evidence is separate. These results do not expand the equality/hash or
geodetic calculation runtime contract.
