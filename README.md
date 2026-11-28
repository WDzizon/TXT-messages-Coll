cd ~/lod-server-support-lod-only &&
> git pull --ff-only origin feat/lod-only-preservation-1.21.1 &&
> git log -1 --oneline &&
> ./gradlew --console=plain :common:test :neoforge:test :neoforge:compileGametestJava :neoforge:runGameTestServer :neoforge:build
remote: Enumerating objects: 31, done.
remote: Counting objects: 100% (31/31), done.
remote: Compressing objects: 100% (14/14), done.
remote: Total 16 (delta 9), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (16/16), 2.97 KiB | 160.00 KiB/s, done.
From https://github.com/WDzizon/lod-server-support-lod-only
 * branch                feat/lod-only-preservation-1.21.1 -> FETCH_HEAD
   c449cec22..aa1cf9d20  feat/lod-only-preservation-1.21.1 -> origin/feat/lod-only-preservation-1.21.1
Updating c449cec22..aa1cf9d20
Fast-forward
 docs/planning/lod-only-preservation-plan.md                                              | 41 +++++++++++++++++++++++++++++++++++++++++
 neoforge/build.gradle                                                                    |  2 ++
 neoforge/src/main/java/dev/vox/lss/neoforge/lodonly/LodOnlyStagedAnvilPayloadReader.java | 33 +++++++++++++++++++++++++++------
 3 files changed, 70 insertions(+), 6 deletions(-)
aa1cf9d20 (HEAD -> feat/lod-only-preservation-1.21.1, origin/feat/lod-only-preservation-1.21.1) Decouple staged compression decoding from Minecraft test runtime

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

> Task :neoforge:compileJava FAILED
/home/wdzizon/lod-server-support-lod-only/neoforge/src/main/java/dev/vox/lss/neoforge/lodonly/LodOnlyStagedAnvilPayloadReader.java:603: error: cannot find symbol
                try (InputStream decoded = version.wrap(compressed)) {
                                           ^
  symbol:   variable version
  location: class LodOnlyStagedAnvilPayloadReader
1 error

[Incubating] Problems report is available at: file:///home/wdzizon/lod-server-support-lod-only/build/reports/problems/problems-report.html

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':neoforge:compileJava' (registered by plugin class 'org.gradle.api.plugins.JavaBasePlugin').
> Compilation failed; see the compiler output below.
  /home/wdzizon/lod-server-support-lod-only/neoforge/src/main/java/dev/vox/lss/neoforge/lodonly/LodOnlyStagedAnvilPayloadReader.java:603: error: cannot find symbol
                  try (InputStream decoded = version.wrap(compressed)) {
                                             ^
    symbol:   variable version
    location: class LodOnlyStagedAnvilPayloadReader
  1 error

* Try:
> Check your code and dependencies to fix the compilation error(s)
> Run with --scan to get full insights from a Build Scan (powered by Develocity).

BUILD FAILED in 3s
13 actionable tasks: 1 executed, 12 up-to-date
