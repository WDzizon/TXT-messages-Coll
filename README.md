cd ~/lod-server-support-lod-only &&
> git pull --ff-only origin feat/lod-only-preservation-1.21.1 &&
> git log -1 --oneline &&
> ./gradlew --console=plain --rerun-tasks :common:test :neoforge:test :neoforge:compileGametestJava :neoforge:runGameTestServer :neoforge:build
remote: Enumerating objects: 56, done.
remote: Counting objects: 100% (56/56), done.
remote: Compressing objects: 100% (27/27), done.
remote: Total 37 (delta 15), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (37/37), 4.27 KiB | 168.00 KiB/s, done.
From https://github.com/WDzizon/lod-server-support-lod-only
 * branch                feat/lod-only-preservation-1.21.1 -> FETCH_HEAD
   4f384bf57..7efdaa66c  feat/lod-only-preservation-1.21.1 -> origin/feat/lod-only-preservation-1.21.1
Updating 4f384bf57..7efdaa66c
Fast-forward
 docs/planning/lod-only-preservation-plan.md                                                   |  6 +++++-
 neoforge/src/main/java/dev/vox/lss/neoforge/lodonly/LodOnlyStagedAnvilBatchInspector.java     | 65 +++++++++++++++++++++++++++++++++++++++++++----------------------
 neoforge/src/test/java/dev/vox/lss/neoforge/lodonly/LodOnlyStagedAnvilBatchInspectorTest.java | 30 +++++++++++++++++++++++++++---
 3 files changed, 75 insertions(+), 26 deletions(-)
7efdaa66c (HEAD -> feat/lod-only-preservation-1.21.1, origin/feat/lod-only-preservation-1.21.1) Keep streaming JUnit tests off the Minecraft NBT runtime

> Configure project :fabric
Fabric Loom: 1.17.13

> Configure project :sponge
SpongePowered Plugin 'GRADLE' Toolset Version '2.3.0'
Targeting Minecraft '1.21.1' on a 'SERVER' platform

> Task :neoforge:createMinecraftArtifacts
Loaded 131 artifacts from /home/wdzizon/lod-server-support-lod-only/neoforge/build/tmp/createMinecraftArtifacts/nfrt_artifact_manifest.properties
*** Started working on downloadJson
 ✓ Completed downloadJson in 0.04s
*** Started working on downloadClient
*** Started working on downloadClientMappings
*** Started working on downloadServer
 ✓ Completed downloadClient in 0.09s
 ✓ Completed downloadClientMappings in 0.09s
 ✓ Completed downloadServer in 0.09s
*** Started working on mergeMappings
 ♻ Used cache of mergeMappings in 0.00s
*** Started working on stripClient
 ♻ Used cache of stripClient in 0.00s
*** Started working on extractServer
 ♻ Used cache of extractServer in 0.00s
*** Started working on stripServer
 ♻ Used cache of stripServer in 0.00s

> Task :common:compileJava
Note: /home/wdzizon/lod-server-support-lod-only/common/src/main/java/dev/vox/lss/common/config/LegacySettingsMigration.java uses or overrides a deprecated API.
Note: Recompile with -Xlint:deprecation for details.

> Task :common:compileSqliteBridgeJava
> Task :common:generateSqliteRuntime
> Task :common:processResources
> Task :common:classes

> Task :neoforge:createMinecraftArtifacts
*** Started working on merge
 ♻ Used cache of merge in 0.00s
*** Started working on rename
 ♻ Used cache of rename in 0.00s
*** Started working on decompile
 ♻ Used cache of decompile in 0.00s
*** Started working on inject
 ♻ Used cache of inject in 0.00s
*** Started working on patch
 ♻ Used cache of patch in 0.00s
*** Started working on applyNeoforgePatches
 ♻ Used cache of applyNeoforgePatches in 0.00s
*** Started working on transformSources
 ♻ Used cache of transformSources in 0.00s
*** Started working on recompile
 ♻ Used cache of recompile in 0.00s
*** Started working on sourcesWithNeoForge
 ♻ Used cache of sourcesWithNeoForge in 0.00s
*** Started working on compiledWithNeoForge
 ♻ Used cache of compiledWithNeoForge in 0.00s
*** Started working on sourcesAndCompiledWithNeoForge
 ♻ Used cache of sourcesAndCompiledWithNeoForge in 0.00s

> Task :common:shadowJar
> Task :common:compileTestFixturesJava
> Task :common:processTestFixturesResources
> Task :common:testFixturesClasses
> Task :common:testFixturesJar

> Task :neoforge:createMinecraftArtifacts
Total runtime: 4.29s


> Task :neoforge:compileJava
Note: /home/wdzizon/lod-server-support-lod-only/xplat/src/main/java/dev/vox/lss/compat/XaeroTileExtractor.java uses or overrides a deprecated API.
Note: Recompile with -Xlint:deprecation for details.

> Task :neoforge:processResources
> Task :neoforge:classes
> Task :neoforge:jarJar NO-SOURCE
> Task :neoforge:jar SKIPPED
> Task :neoforge:generateJarJarMetadata

> Task :common:compileTestJava
Note: /home/wdzizon/lod-server-support-lod-only/common/src/test/java/dev/vox/lss/common/wire/IdentityCodecTest.java uses unchecked or unsafe operations.
Note: Recompile with -Xlint:unchecked for details.

> Task :common:processTestResources
> Task :common:testClasses
> Task :neoforge:shadowJar
> Task :neoforge:compileTestJava
> Task :neoforge:processTestResources NO-SOURCE
> Task :neoforge:testClasses
> Task :neoforge:test

> Task :neoforge:compileGametestJava
/home/wdzizon/lod-server-support-lod-only/neoforge/src/gametest/java/dev/vox/lss/neoforge/gametest/LSSNeoGameTests.java:292: warning: [removal] makeMockServerPlayerInLevel() in GameTestHelper has been deprecated and marked for removal
            var firstPlayer = helper.makeMockServerPlayerInLevel();
                                    ^
/home/wdzizon/lod-server-support-lod-only/neoforge/src/gametest/java/dev/vox/lss/neoforge/gametest/LSSNeoGameTests.java:313: warning: [removal] makeMockServerPlayerInLevel() in GameTestHelper has been deprecated and marked for removal
            var secondPlayer = helper.makeMockServerPlayerInLevel();
                                     ^
/home/wdzizon/lod-server-support-lod-only/neoforge/src/gametest/java/dev/vox/lss/neoforge/gametest/LSSNeoGameTests.java:430: warning: [removal] makeMockServerPlayerInLevel() in GameTestHelper has been deprecated and marked for removal
        var player = helper.makeMockServerPlayerInLevel();
                           ^
/home/wdzizon/lod-server-support-lod-only/neoforge/src/gametest/java/dev/vox/lss/neoforge/gametest/LSSNeoGameTests.java:446: warning: [removal] makeMockServerPlayerInLevel() in GameTestHelper has been deprecated and marked for removal
        var player = helper.makeMockServerPlayerInLevel();
                           ^
/home/wdzizon/lod-server-support-lod-only/neoforge/src/gametest/java/dev/vox/lss/neoforge/gametest/LSSNeoGameTests.java:463: warning: [removal] makeMockServerPlayerInLevel() in GameTestHelper has been deprecated and marked for removal
        var player = helper.makeMockServerPlayerInLevel();
                           ^
5 warnings

> Task :neoforge:processGametestResources
> Task :neoforge:gametestClasses

> Task :neoforge:downloadAssets
Loaded 131 artifacts from /home/wdzizon/lod-server-support-lod-only/neoforge/build/tmp/downloadAssets/nfrt_artifact_manifest.properties
Downloading asset index 17
Using Minecraft asset root: /home/wdzizon/.gradle/caches/neoformruntime/assets
  ↓ https://piston-meta.mojang.com/v1/packages/cad0b8152ca4f766217470e74695403d76592f92/17.json

> Task :neoforge:writeGameTestServerLegacyClasspath
> Task :neoforge:prepareGameTestServerRun

> Task :neoforge:runGameTestServer
WARN StatusConsoleListener Advanced terminal features are not available in this environment
[15:42:41] [main/INFO] [cp.mo.mo.Launcher/MODLAUNCHER]: ModLauncher running: args [--launchTarget, forgeserverdev, --gameDir, ., --fml.fmlVersion, 4.0.45, --fml.mcVersion, 1.21.1, --fml.neoForgeVersion, 21.1.267, --fml.neoFormVersion, 20240808.144430]
[15:42:41] [main/INFO] [cp.mo.mo.Launcher/MODLAUNCHER]: JVM identified as Ubuntu OpenJDK 64-Bit Server VM 21.0.13.1+2-1-24.04.1-Ubuntu
[15:42:41] [main/INFO] [cp.mo.mo.Launcher/MODLAUNCHER]: ModLauncher 11.0.5+main.901c6ea8 starting: java version 21.0.13.1 by Ubuntu; OS Linux arch amd64 version 6.18.40.1-microsoft-standard-WSL2
[15:42:41] [main/INFO] [ne.ne.fm.lo.ImmediateWindowHandler/]: ImmediateWindowProvider not loading because launch target is forgeserverdev
[15:42:41] [main/INFO] [mixin/]: SpongePowered MIXIN Subsystem Version=0.8.7 Source=union:/home/wdzizon/.gradle/caches/modules-2/files-2.1/net.fabricmc/sponge-mixin/0.16.4+mixin.0.8.7/26d01f0567ab46e9ca0d2ed89d0ecc11aadbd433/sponge-mixin-0.16.4+mixin.0.8.7.jar%2398!/ Service=ModLauncher Env=SERVER
[15:42:42] [main/INFO] [ne.ne.fm.lo.mo.lo.JarInJarDependencyLocator/]: Found 2 dependencies adding them to mods collection
[15:42:42] [main/INFO] [ne.ne.fm.lo.mo.ModDiscoverer/]:
     Mod List:
                Name Version (Mod Id)

                LOD Server Support 0.23.0 (lss)
                LSS NeoForge GameTests 1.0.0 (lsstest)
                Minecraft 1.21.1 (minecraft)
                NeoForge 21.1.267 (neoforge)
[15:42:43] [main/INFO] [mixin/]: Compatibility level set to JAVA_21
[15:42:43] [main/INFO] [cp.mo.mo.LaunchServiceHandler/MODLAUNCHER]: Launching target 'forgeserverdev' with arguments [--gameDir, .]
[15:42:44] [main/INFO] [MixinExtras|Service/]: Initializing MixinExtras via com.llamalad7.mixinextras.service.MixinExtrasServiceImpl(version=0.5.5).
[15:42:53] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, location] and [teleport, destination] with inputs: [0.1 -0.5 .9, 0 0 0]
[15:42:53] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, location] and [teleport, targets] with inputs: [0.1 -0.5 .9, 0 0 0]
[15:42:53] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, destination] and [teleport, targets] with inputs: [Player, 0123, @e, dd12be42-52a9-4a91-a8a1-11c01849e498]
[15:42:53] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, targets] and [teleport, destination] with inputs: [Player, 0123, dd12be42-52a9-4a91-a8a1-11c01849e498]
[15:42:53] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, targets, location] and [teleport, targets, destination] with inputs: [0.1 -0.5 .9, 0 0 0]
[15:42:53] [modloading-worker-0/INFO] [ne.ne.ne.co.NeoForgeMod/NEOFORGE-MOD]: NeoForge mod loading, version 21.1.267, for MC 1.21.1
[15:42:54] [main/INFO] [mojang/YggdrasilAuthenticationService]: Environment: Environment[sessionHost=https://sessionserver.mojang.com, servicesHost=https://api.minecraftservices.com, name=PROD]
[15:42:54] [main/WARN] [minecraft/VanillaPackResourcesBuilder]: Assets URL 'union:/home/wdzizon/lod-server-support-lod-only/neoforge/build/moddev/artifacts/neoforge-21.1.267.jar%23132!/assets/.mcassetsroot' uses unexpected schema
[15:42:54] [main/WARN] [minecraft/VanillaPackResourcesBuilder]: Assets URL 'union:/home/wdzizon/lod-server-support-lod-only/neoforge/build/moddev/artifacts/neoforge-21.1.267.jar%23132!/data/.mcassetsroot' uses unexpected schema
[15:42:54] [main/INFO] [ne.ne.ne.ga.GameTestHooks/]: Enabled Gametest Namespaces: [lsstest]
[15:42:55] [main/INFO] [minecraft/RecipeManager]: Loaded 1291 recipes
[15:42:55] [main/INFO] [minecraft/AdvancementTree]: Loaded 1400 advancements
[15:42:57] [Server thread/INFO] [minecraft/MinecraftServer]: Preparing start region for dimension minecraft:overworld
[15:42:57] [worldgen/INFO] [minecraft/LoggerChunkProgressListener]: Preparing spawn area: 2%
[15:42:57] [Server thread/INFO] [minecraft/LoggerChunkProgressListener]: Time elapsed: 214 ms
[15:42:57] [Server thread/INFO] [minecraft/GameTestServer]: Started game test server
[15:42:57] [Server thread/INFO] [ne.ne.ne.se.pe.PermissionAPI/]: Successfully initialized permission handler neoforge:default_handler
[15:42:57] [Server thread/INFO] [LSS/]: LOD-only durable archive ready: LOD-only archive: state=ready schema=2 queue=0/4096 visit_history=positive-only absence=unknown invalidations_pending=0 invalidation_jobs=0/0/0 invalidation_batches=0 archive_write_batches=0 invalidation_active=false invalidation_last_started_age_ms=-1 invalidation_last_completed_age_ms=-1 egress_invalidation_blocked=false egress_visit_publication_blocked=false archive_untrusted=false session_visits=0 session_visit_overflow=false session_invalidations=0 session_invalidation_overflow=false tracking_started_ms=1795934577912
[15:42:57] [Server thread/INFO] [LSS/]: Starting LSS LOD request processing service
[15:42:58] [Server thread/INFO] [LSS/]: LOD store active (driver=private/3.49.1.0). It stores served LOD bytes under <world>/lss-lod/ and, once fully warmed, occupies roughly as much space as the region files themselves. It is DERIVED data — deleting lss-lod/ is always safe. Set storage.lod_store.enabled to false and restart to disable; storage.lod_store.max_size_mib bounds its size after reload.
[15:42:58] [Server thread/INFO] [LSS/]: Effective config: useNbtTranscode=true, diskReaderThreads=3, useCompressedColumns=true, useBackgroundReadSplit=true, useSelectiveNbtParse=true, maxConcurrentDiskReads=2
[15:42:58] [LSS LOD Store SQLite/INFO] [LSS/]: LOD store sweep [minecraft:overworld]: 3 changed region(s), dropped 0 stale + 0 vanished-region row(s)
[15:42:58] [LSS Store Backfill/INFO] [LSS/]: Store backfill: 95 region(s) to process, estimated ~61 MB of new deposits (uncapped)
[15:42:58] [Server thread/INFO] [LSS/]: Dirty content filter: seeded 49 already-loaded chunk(s)
[15:42:58] [Server thread/INFO] [minecraft/GameTestServer]: 48 tests are now running at position 4050631, -59, -8788022!
[15:42:58] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedAnvilBatchInspection:0' (1 tests)...
[15:42:58] [Server thread/INFO] [minecraft/GameTestServer]: [                                                ]
[15:42:58] [Server thread/INFO] [minecraft/GameTestServer]: [                                                ]
[15:42:59] [Server thread/INFO] [minecraft/GameTestServer]: [                                                ]
[15:42:59] [Server thread/INFO] [minecraft/GameTestServer]: [                                                ]
[15:42:59] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedAnvilMetadata:0' (4 tests)...
[15:42:59] [Server thread/INFO] [minecraft/GameTestServer]: [+                                               ]
[15:42:59] [Server thread/INFO] [minecraft/GameTestServer]: [++                                              ]
[15:42:59] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyPoiMutation:0' (1 tests)...
[15:42:59] [Server thread/INFO] [minecraft/GameTestServer]: [+++++                                           ]
[15:42:59] [Server thread/INFO] [minecraft/GameTestServer]: [+++++                                           ]
[15:42:59] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyArchiveLifecycle:0' (1 tests)...
[15:42:59] [Server thread/INFO] [minecraft/GameTestServer]: [++++++                                          ]
[15:42:59] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 1 at (1.5, -60.0, -4.5)
[15:42:59] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[15:43:00] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 2 at (-9.5, -60.0, -5.5)
[15:43:00] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[15:43:00] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlySideStoreCombined:0' (1 tests)...
[15:43:00] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++                                         ]
[15:43:00] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++                                         ]
[15:43:00] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedAnvilNbt:0' (3 tests)...
[15:43:00] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++                                        ]
[15:43:01] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedPoiMetadata:0' (1 tests)...
[15:43:01] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++                                     ]
[15:43:01] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyChunkMapMutation:0' (1 tests)...
[15:43:01] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++                                    ]
[15:43:01] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'defaultBatch:0' (12 tests)...
[15:43:01] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++                                   ]
[15:43:01] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 4 at (-5.5, -60.0, 8.5)
[15:43:01] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[15:43:01] [Server thread/INFO] [LSS/]: LSS handshake received from test-mock-player (protocol v20, capabilities=0)
[15:43:01] [Server thread/INFO] [LSS/]: Player test-mock-player has no LOD consumer (caps=0), skipping LOD registration
[15:43:01] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 5 at (8.5, -60.0, 10.5)
[15:43:01] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[15:43:01] [Server thread/INFO] [LSS/]: LSS handshake received from test-mock-player (protocol v20, capabilities=1)
[15:43:01] [Server thread/INFO] [LSS/]: Player test-mock-player registered for LSS LOD request processing (caps=1)
[15:43:01] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 6 at (6.5, -60.0, 7.5)
[15:43:01] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[15:43:01] [Server thread/INFO] [LSS/]: LSS handshake received from test-mock-player (protocol v9999, capabilities=1)
[15:43:01] [Server thread/WARN] [LSS/]: Player test-mock-player has incompatible LSS protocol version 9999 (server: 20), skipping LOD distribution
[15:43:01] [Server thread/WARN] [LSS/]: Auxiliary snapshot eligibility inspection failed; normal LOD delivery continues without archiving
java.lang.IllegalStateException: synthetic metadata observer failure
        at TRANSFORMER/lsstest@1.0.0/dev.vox.lss.neoforge.gametest.LSSNeoGameTests.lambda$generationObserverFailurePreservesNormalResult$7(LSSNeoGameTests.java:407) ~[%23134!/:?] {re:classloading}
        at TRANSFORMER/lss@0.23.0/dev.vox.lss.networking.server.ChunkGenerationService.tick(ChunkGenerationService.java:249) ~[%23135!/:?] {re:classloading}
        at TRANSFORMER/lsstest@1.0.0/dev.vox.lss.neoforge.gametest.LSSNeoGameTests.generationObserverFailurePreservesNormalResult(LSSNeoGameTests.java:415) ~[%23134!/:?] {re:classloading}
        at java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:103) ~[?:?] {}
        at java.base/java.lang.reflect.Method.invoke(Method.java:580) ~[?:?] {}
        at TRANSFORMER/minecraft@1.21.1/net.minecraft.gametest.framework.GameTestRegistry.lambda$turnMethodIntoConsumer$5(GameTestRegistry.java:157) ~[neoforge-21.1.267.jar%23132!/:?] {re:classloading}
        at TRANSFORMER/minecraft@1.21.1/net.minecraft.gametest.framework.TestFunction.run(TestFunction.java:40) ~[neoforge-21.1.267.jar%23132!/:?] {re:classloading}
        at TRANSFORMER/minecraft@1.21.1/net.minecraft.gametest.framework.GameTestInfo.startTest(GameTestInfo.java:162) ~[neoforge-21.1.267.jar%23132!/:?] {re:classloading,pl:accesstransformer:B}
        at TRANSFORMER/minecraft@1.21.1/net.minecraft.gametest.framework.GameTestInfo.tickInternal(GameTestInfo.java:124) ~[neoforge-21.1.267.jar%23132!/:?] {re:classloading,pl:accesstransformer:B}
        at TRANSFORMER/minecraft@1.21.1/net.minecraft.gametest.framework.GameTestInfo.tick(GameTestInfo.java:107) ~[neoforge-21.1.267.jar%23132!/:?] {re:classloading,pl:accesstransformer:B}
        at TRANSFORMER/minecraft@1.21.1/net.minecraft.gametest.framework.GameTestTicker.lambda$tick$0(GameTestTicker.java:39) ~[neoforge-21.1.267.jar%23132!/:?] {re:classloading}
        at java.base/java.util.concurrent.CopyOnWriteArrayList.forEach(CopyOnWriteArrayList.java:891) ~[?:?] {}
        at TRANSFORMER/minecraft@1.21.1/net.minecraft.gametest.framework.GameTestTicker.tick(GameTestTicker.java:39) ~[neoforge-21.1.267.jar%23132!/:?] {re:classloading}
        at TRANSFORMER/minecraft@1.21.1/net.minecraft.server.MinecraftServer.tickChildren(MinecraftServer.java:1055) ~[neoforge-21.1.267.jar%23132!/:?] {re:mixin,pl:accesstransformer:B,re:classloading,pl:accesstransformer:B,pl:mixin:APP:lss.neoforge.mixins.json:ServerStopCompletionHook from mod lss,pl:mixin:A}
        at TRANSFORMER/minecraft@1.21.1/net.minecraft.server.MinecraftServer.tickServer(MinecraftServer.java:917) ~[neoforge-21.1.267.jar%23132!/:?] {re:mixin,pl:accesstransformer:B,re:classloading,pl:accesstransformer:B,pl:mixin:APP:lss.neoforge.mixins.json:ServerStopCompletionHook from mod lss,pl:mixin:A}
        at TRANSFORMER/minecraft@1.21.1/net.minecraft.gametest.framework.GameTestServer.tickServer(GameTestServer.java:168) ~[neoforge-21.1.267.jar%23132!/:?] {re:classloading}
        at TRANSFORMER/minecraft@1.21.1/net.minecraft.server.MinecraftServer.runServer(MinecraftServer.java:707) ~[neoforge-21.1.267.jar%23132!/:?] {re:mixin,pl:accesstransformer:B,re:classloading,pl:accesstransformer:B,pl:mixin:APP:lss.neoforge.mixins.json:ServerStopCompletionHook from mod lss,pl:mixin:A}
        at TRANSFORMER/minecraft@1.21.1/net.minecraft.server.MinecraftServer.lambda$spin$2(MinecraftServer.java:267) ~[neoforge-21.1.267.jar%23132!/:?] {re:mixin,pl:accesstransformer:B,re:classloading,pl:accesstransformer:B,pl:mixin:APP:lss.neoforge.mixins.json:ServerStopCompletionHook from mod lss,pl:mixin:A}
        at java.base/java.lang.Thread.run(Thread.java:1583) [?:?] {}
[15:43:01] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++_+++++++++                       ]

> Task :common:test

> Task :neoforge:runGameTestServer
[15:43:04] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedEntityMetadata:0' (1 tests)...
[15:43:04] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++                       ]
[15:43:04] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlySideStoreLifecycle:0' (1 tests)...
[15:43:04] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++                      ]
[15:43:04] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyCoordinatedRemoval:0' (1 tests)...
[15:43:04] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++                     ]
[15:43:04] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyEntityStored:0' (1 tests)...
[15:43:04] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++                    ]
[15:43:04] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyOfflineInspectionSession:0' (1 tests)...
[15:43:04] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++                   ]
[15:43:05] [Server thread/WARN] [minecraft/RegionFile]: Region file /tmp/lss-offline-inspection-staging-6595927752468077723/.lss-offline-stage-12245171184269754344/region/r.0.0.mca has truncated header: 1
[15:43:05] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyEntityMutation:0' (1 tests)...
[15:43:05] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++                  ]
[15:43:05] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyEntityWorkerGate:0' (1 tests)...
[15:43:05] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++++                 ]
[15:43:05] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedAnvilPayload:0' (4 tests)...
[15:43:05] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++                ]
[15:43:05] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++                ]
[15:43:05] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyPoiWorkerGate:0' (1 tests)...
[15:43:05] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++            ]
[15:43:05] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyBroadcast:0' (1 tests)...
[15:43:05] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++++++++++           ]
[15:43:05] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyLiveChunkMapRemoval:0' (1 tests)...
[15:43:05] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++++          ]
[15:43:05] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyEntityAdmission:0' (1 tests)...
[15:43:05] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++++++++++++         ]
[15:43:05] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++++++++++++         ]
[15:43:05] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStorage:0' (6 tests)...
[15:43:05] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++++++        ]
[15:43:05] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyOfflineWorldSessionLease:0' (1 tests)...
[15:43:06] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++++++++++++  ]
[15:43:06] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyTicketMutation:0' (1 tests)...
[15:43:06] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++++++++++++++++++++ ]
[15:43:06] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++++++++++++++]
[15:43:06] [Server thread/INFO] [minecraft/GameTestServer]: ========= 48 GAME TESTS COMPLETE IN 7.627 s ======================
[15:43:06] [Server thread/INFO] [minecraft/GameTestServer]: All 48 required tests passed :)
[15:43:06] [Server thread/INFO] [minecraft/GameTestServer]: ====================================================
[15:43:06] [Server thread/INFO] [LSS/]: Stopping LSS LOD generation admissions before final world save
[15:43:06] [Server thread/INFO] [minecraft/MinecraftServer]: Stopping server
[15:43:06] [Server thread/INFO] [minecraft/MinecraftServer]: Saving players
[15:43:06] [Server thread/INFO] [minecraft/ServerGamePacketListenerImpl]: test-mock-player lost connection: Server closed
[15:43:06] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player left the game
[15:43:06] [Server thread/INFO] [minecraft/ServerGamePacketListenerImpl]: test-mock-player lost connection: Server closed
[15:43:06] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player left the game
[15:43:06] [Server thread/INFO] [minecraft/ServerGamePacketListenerImpl]: test-mock-player lost connection: Server closed
[15:43:06] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player left the game
[15:43:06] [Server thread/INFO] [minecraft/MinecraftServer]: Saving worlds
[15:43:06] [Server thread/INFO] [minecraft/MinecraftServer]: Saving chunks for level 'ServerLevel[Test Level]'/minecraft:overworld
[15:43:09] [Server thread/INFO] [minecraft/MinecraftServer]: Saving chunks for level 'ServerLevel[Test Level]'/minecraft:the_end
[15:43:09] [Server thread/INFO] [minecraft/MinecraftServer]: Saving chunks for level 'ServerLevel[Test Level]'/minecraft:the_nether
[15:43:09] [Server thread/INFO] [minecraft/MinecraftServer]: ThreadedAnvilChunkStorage (world): All chunks are saved
[15:43:09] [Server thread/INFO] [minecraft/MinecraftServer]: ThreadedAnvilChunkStorage (DIM1): All chunks are saved
[15:43:09] [Server thread/INFO] [minecraft/MinecraftServer]: ThreadedAnvilChunkStorage (DIM-1): All chunks are saved
[15:43:09] [Server thread/INFO] [minecraft/MinecraftServer]: ThreadedAnvilChunkStorage: All dimensions are saved
[15:43:09] [Server thread/INFO] [LSS/]: Stopping LSS LOD request processing service
[15:43:09] [LSS Store Backfill/INFO] [LSS/]: Store backfill stopped: 5 regions, 57 deposited, 1649 skipped, 0 errors, 2 pauses
[15:43:09] [Server thread/INFO] [minecraft/GameTestServer]: Game test server shutting down

> Task :neoforge:assemble
> Task :neoforge:vssJar
> Task :neoforge:check
> Task :neoforge:build

[Incubating] Problems report is available at: file:///home/wdzizon/lod-server-support-lod-only/build/reports/problems/problems-report.html

Deprecated Gradle features were used in this build, making it incompatible with Gradle 10.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

For more on this, please refer to https://docs.gradle.org/9.5.1/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.

BUILD SUCCESSFUL in 3m 2s
25 actionable tasks: 25 executed
