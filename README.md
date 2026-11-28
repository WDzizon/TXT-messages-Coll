cd ~/lod-server-support-lod-only &&
> git pull --ff-only origin feat/lod-only-preservation-1.21.1 &&
> git log -1 --oneline &&
> ./gradlew --console=plain :common:test :neoforge:test :neoforge:compileGametestJava :neoforge:runGameTestServer :neoforge:build
remote: Enumerating objects: 116, done.
remote: Counting objects: 100% (116/116), done.
remote: Compressing objects: 100% (67/67), done.
remote: Total 91 (delta 33), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (91/91), 20.79 KiB | 591.00 KiB/s, done.
From https://github.com/WDzizon/lod-server-support-lod-only
 * branch                feat/lod-only-preservation-1.21.1 -> FETCH_HEAD
   8cc25f74e..c449cec22  feat/lod-only-preservation-1.21.1 -> origin/feat/lod-only-preservation-1.21.1
Updating 8cc25f74e..c449cec22
Fast-forward
 docs/planning/lod-only-preservation-plan.md                                                |  65 ++++++-
 .../src/gametest/java/dev/vox/lss/neoforge/gametest/LodOnlyStagedAnvilPayloadGameTest.java | 161 +++++++++++++++++
 neoforge/src/main/java/dev/vox/lss/neoforge/lodonly/LodOnlyOfflineWorldAnvilScanner.java   |  60 ++++---
 neoforge/src/main/java/dev/vox/lss/neoforge/lodonly/LodOnlyStagedAnvilBatchInspector.java  | 326 ++++++++++++++++++++++++++++++++++
 neoforge/src/main/java/dev/vox/lss/neoforge/lodonly/LodOnlyStagedAnvilPayloadReader.java   | 417 +++++++++++++++++++++++++++++++++++++++++++-
 .../src/test/java/dev/vox/lss/neoforge/lodonly/LodOnlyOfflineWorldAnvilScannerTest.java    |   4 +
 6 files changed, 998 insertions(+), 35 deletions(-)
 create mode 100644 neoforge/src/main/java/dev/vox/lss/neoforge/lodonly/LodOnlyStagedAnvilBatchInspector.java
c449cec22 (HEAD -> feat/lod-only-preservation-1.21.1, origin/feat/lod-only-preservation-1.21.1) Avoid redundant staged region reparsing in batch pass

> Configure project :fabric
Fabric Loom: 1.17.13

> Configure project :sponge
SpongePowered Plugin 'GRADLE' Toolset Version '2.3.0'
Targeting Minecraft '1.21.1' on a 'SERVER' platform

> Task :common:compileJava UP-TO-DATE
> Task :common:compileSqliteBridgeJava UP-TO-DATE
> Task :common:generateSqliteRuntime UP-TO-DATE
> Task :common:processResources UP-TO-DATE
> Task :common:classes UP-TO-DATE
> Task :common:shadowJar UP-TO-DATE
> Task :common:compileTestFixturesJava UP-TO-DATE
> Task :common:processTestFixturesResources UP-TO-DATE
> Task :common:testFixturesClasses UP-TO-DATE
> Task :common:testFixturesJar UP-TO-DATE
> Task :common:compileTestJava UP-TO-DATE
> Task :common:processTestResources UP-TO-DATE
> Task :common:testClasses UP-TO-DATE
> Task :common:test UP-TO-DATE
> Task :neoforge:createMinecraftArtifacts UP-TO-DATE
> Task :neoforge:compileJava
> Task :neoforge:processResources UP-TO-DATE
> Task :neoforge:classes
> Task :neoforge:jarJar NO-SOURCE
> Task :neoforge:jar SKIPPED
> Task :neoforge:generateJarJarMetadata UP-TO-DATE
> Task :neoforge:shadowJar
> Task :neoforge:compileTestJava
> Task :neoforge:processTestResources NO-SOURCE
> Task :neoforge:testClasses

> Task :neoforge:test FAILED

LodOnlyOfflineWorldAnvilScannerTest > stagesAndBatchInspectsAllStandardRootsThenCleansOnlyTheExternalCopy() FAILED
    java.lang.NoClassDefFoundError at LodOnlyOfflineWorldAnvilScannerTest.java:107
        Caused by: java.lang.ClassNotFoundException at LodOnlyOfflineWorldAnvilScannerTest.java:107

92 tests completed, 1 failed

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':neoforge:test'.
> There were failing tests. See the report at: file:///home/wdzizon/lod-server-support-lod-only/neoforge/build/reports/tests/test/index.html

* Try:
> Run with --scan to get full insights from a Build Scan (powered by Develocity).

BUILD FAILED in 5s
18 actionable tasks: 4 executed, 14 up-to-date
