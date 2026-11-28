cd ~/lod-server-support-lod-only &&
> git pull --ff-only origin feat/lod-only-preservation-1.21.1 &&
> git log -1 --oneline &&
> ./gradlew --console=plain :common:test :neoforge:test :neoforge:compileGametestJava :neoforge:runGameTestServer :neoforge:build
remote: Enumerating objects: 58, done.
remote: Counting objects: 100% (58/58), done.
remote: Compressing objects: 100% (28/28), done.
remote: Total 40 (delta 15), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (40/40), 9.83 KiB | 359.00 KiB/s, done.
From https://github.com/WDzizon/lod-server-support-lod-only
 * branch                feat/lod-only-preservation-1.21.1 -> FETCH_HEAD
   caf58cba2..4d8899901  feat/lod-only-preservation-1.21.1 -> origin/feat/lod-only-preservation-1.21.1
Updating caf58cba2..4d8899901
Fast-forward
 common/src/main/java/dev/vox/lss/common/lodonly/LodOnlyOfflineInspectionSession.java       |  91 +++++++++++++++++++++++++
 .../src/test/java/dev/vox/lss/common/lodonly/LodOnlyOfflineInspectionSessionVisitTest.java | 160 ++++++++++++++++++++++++++++++++++++++++++++
 docs/planning/lod-only-preservation-plan.md                                                | 119 ++++++++++++++++++++++++++++----
 3 files changed, 358 insertions(+), 12 deletions(-)
 create mode 100644 common/src/test/java/dev/vox/lss/common/lodonly/LodOnlyOfflineInspectionSessionVisitTest.java
4d8899901 (HEAD -> feat/lod-only-preservation-1.21.1, origin/feat/lod-only-preservation-1.21.1) Cover duplicate and second positive visit keys in batch test

> Configure project :fabric
Fabric Loom: 1.17.13

> Configure project :sponge
SpongePowered Plugin 'GRADLE' Toolset Version '2.3.0'
Targeting Minecraft '1.21.1' on a 'SERVER' platform

> Task :common:compileJava
> Task :common:compileSqliteBridgeJava UP-TO-DATE
> Task :common:generateSqliteRuntime UP-TO-DATE
> Task :common:processResources UP-TO-DATE
> Task :common:classes
> Task :neoforge:createMinecraftArtifacts UP-TO-DATE
> Task :common:shadowJar
> Task :common:compileTestFixturesJava UP-TO-DATE
> Task :common:processTestFixturesResources UP-TO-DATE
> Task :common:testFixturesClasses UP-TO-DATE
> Task :common:testFixturesJar UP-TO-DATE
> Task :common:compileTestJava
> Task :common:processTestResources UP-TO-DATE
> Task :common:testClasses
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

> Task :neoforge:processGametestResources UP-TO-DATE
> Task :neoforge:gametestClasses
> Task :neoforge:downloadAssets UP-TO-DATE
> Task :neoforge:writeGameTestServerLegacyClasspath UP-TO-DATE
> Task :neoforge:prepareGameTestServerRun UP-TO-DATE

> Task :neoforge:runGameTestServer
WARN StatusConsoleListener Advanced terminal features are not available in this environment
[04:05:29] [main/INFO] [cp.mo.mo.Launcher/MODLAUNCHER]: ModLauncher running: args [--launchTarget, forgeserverdev, --gameDir, ., --fml.fmlVersion, 4.0.45, --fml.mcVersion, 1.21.1, --fml.neoForgeVersion, 21.1.267, --fml.neoFormVersion, 20240808.144430]
[04:05:29] [main/INFO] [cp.mo.mo.Launcher/MODLAUNCHER]: JVM identified as Ubuntu OpenJDK 64-Bit Server VM 21.0.13.1+2-1-24.04.1-Ubuntu
[04:05:29] [main/INFO] [cp.mo.mo.Launcher/MODLAUNCHER]: ModLauncher 11.0.5+main.901c6ea8 starting: java version 21.0.13.1 by Ubuntu; OS Linux arch amd64 version 6.18.40.1-microsoft-standard-WSL2
[04:05:30] [main/INFO] [ne.ne.fm.lo.ImmediateWindowHandler/]: ImmediateWindowProvider not loading because launch target is forgeserverdev
[04:05:30] [main/INFO] [mixin/]: SpongePowered MIXIN Subsystem Version=0.8.7 Source=union:/home/wdzizon/.gradle/caches/modules-2/files-2.1/net.fabricmc/sponge-mixin/0.16.4+mixin.0.8.7/26d01f0567ab46e9ca0d2ed89d0ecc11aadbd433/sponge-mixin-0.16.4+mixin.0.8.7.jar%2398!/ Service=ModLauncher Env=SERVER
[04:05:30] [main/INFO] [ne.ne.fm.lo.mo.lo.JarInJarDependencyLocator/]: Found 2 dependencies adding them to mods collection
[04:05:30] [main/INFO] [ne.ne.fm.lo.mo.ModDiscoverer/]:
     Mod List:
                Name Version (Mod Id)

                LOD Server Support 0.23.0 (lss)
                LSS NeoForge GameTests 1.0.0 (lsstest)
                Minecraft 1.21.1 (minecraft)
                NeoForge 21.1.267 (neoforge)
[04:05:31] [main/INFO] [mixin/]: Compatibility level set to JAVA_21
[04:05:31] [main/INFO] [cp.mo.mo.LaunchServiceHandler/MODLAUNCHER]: Launching target 'forgeserverdev' with arguments [--gameDir, .]
[04:05:32] [main/INFO] [MixinExtras|Service/]: Initializing MixinExtras via com.llamalad7.mixinextras.service.MixinExtrasServiceImpl(version=0.5.5).
[04:05:39] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, location] and [teleport, destination] with inputs: [0.1 -0.5 .9, 0 0 0]
[04:05:39] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, location] and [teleport, targets] with inputs: [0.1 -0.5 .9, 0 0 0]
[04:05:39] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, destination] and [teleport, targets] with inputs: [Player, 0123, @e, dd12be42-52a9-4a91-a8a1-11c01849e498]
[04:05:39] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, targets] and [teleport, destination] with inputs: [Player, 0123, dd12be42-52a9-4a91-a8a1-11c01849e498]
[04:05:39] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, targets, location] and [teleport, targets, destination] with inputs: [0.1 -0.5 .9, 0 0 0]
[04:05:39] [modloading-worker-0/INFO] [ne.ne.ne.co.NeoForgeMod/NEOFORGE-MOD]: NeoForge mod loading, version 21.1.267, for MC 1.21.1
[04:05:39] [main/INFO] [mojang/YggdrasilAuthenticationService]: Environment: Environment[sessionHost=https://sessionserver.mojang.com, servicesHost=https://api.minecraftservices.com, name=PROD]
[04:05:39] [main/WARN] [minecraft/VanillaPackResourcesBuilder]: Assets URL 'union:/home/wdzizon/lod-server-support-lod-only/neoforge/build/moddev/artifacts/neoforge-21.1.267.jar%23132!/assets/.mcassetsroot' uses unexpected schema
[04:05:39] [main/WARN] [minecraft/VanillaPackResourcesBuilder]: Assets URL 'union:/home/wdzizon/lod-server-support-lod-only/neoforge/build/moddev/artifacts/neoforge-21.1.267.jar%23132!/data/.mcassetsroot' uses unexpected schema
[04:05:39] [main/INFO] [ne.ne.ne.ga.GameTestHooks/]: Enabled Gametest Namespaces: [lsstest]
[04:05:40] [main/INFO] [minecraft/RecipeManager]: Loaded 1291 recipes
[04:05:41] [main/INFO] [minecraft/AdvancementTree]: Loaded 1400 advancements
[04:05:41] [Server thread/INFO] [minecraft/MinecraftServer]: Preparing start region for dimension minecraft:overworld
[04:05:41] [worldgen/INFO] [minecraft/LoggerChunkProgressListener]: Preparing spawn area: 2%
[04:05:42] [Server thread/INFO] [minecraft/LoggerChunkProgressListener]: Time elapsed: 169 ms
[04:05:42] [Server thread/INFO] [minecraft/GameTestServer]: Started game test server
[04:05:42] [Server thread/INFO] [ne.ne.ne.se.pe.PermissionAPI/]: Successfully initialized permission handler neoforge:default_handler
[04:05:42] [Server thread/INFO] [LSS/]: LOD-only durable archive ready: LOD-only archive: state=ready schema=2 queue=0/4096 visit_history=positive-only absence=unknown invalidations_pending=0 invalidation_jobs=0/0/0 invalidation_batches=0 archive_write_batches=0 invalidation_active=false invalidation_last_started_age_ms=-1 invalidation_last_completed_age_ms=-1 egress_invalidation_blocked=false egress_visit_publication_blocked=false archive_untrusted=false session_visits=0 session_visit_overflow=false session_invalidations=0 session_invalidation_overflow=false tracking_started_ms=1795892742403
[04:05:42] [Server thread/INFO] [LSS/]: Starting LSS LOD request processing service
[04:05:42] [Server thread/INFO] [LSS/]: LOD store active (driver=private/3.49.1.0). It stores served LOD bytes under <world>/lss-lod/ and, once fully warmed, occupies roughly as much space as the region files themselves. It is DERIVED data — deleting lss-lod/ is always safe. Set storage.lod_store.enabled to false and restart to disable; storage.lod_store.max_size_mib bounds its size after reload.
[04:05:42] [Server thread/INFO] [LSS/]: Effective config: useNbtTranscode=true, diskReaderThreads=3, useCompressedColumns=true, useBackgroundReadSplit=true, useSelectiveNbtParse=true, maxConcurrentDiskReads=2
[04:05:42] [LSS LOD Store SQLite/INFO] [LSS/]: LOD store sweep [minecraft:overworld]: 2 changed region(s), dropped 0 stale + 0 vanished-region row(s)
[04:05:42] [LSS Store Backfill/INFO] [LSS/]: Store backfill: 95 region(s) to process, estimated ~59 MB of new deposits (uncapped)
[04:05:42] [Server thread/INFO] [LSS/]: Dirty content filter: seeded 49 already-loaded chunk(s)
[04:05:42] [Server thread/INFO] [minecraft/GameTestServer]: 48 tests are now running at position 430237, -59, 4132809!
[04:05:43] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedAnvilBatchInspection:0' (1 tests)...
[04:05:43] [Server thread/INFO] [minecraft/GameTestServer]: [                                                ]
[04:05:43] [Server thread/INFO] [minecraft/GameTestServer]: [                                                ]
[04:05:43] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedAnvilMetadata:0' (4 tests)...
[04:05:43] [Server thread/INFO] [minecraft/GameTestServer]: [+                                               ]
[04:05:43] [Server thread/INFO] [minecraft/GameTestServer]: [+                                               ]
[04:05:43] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyPoiMutation:0' (1 tests)...
[04:05:43] [Server thread/INFO] [minecraft/GameTestServer]: [+++++                                           ]
[04:05:43] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyArchiveLifecycle:0' (1 tests)...
[04:05:43] [Server thread/INFO] [minecraft/GameTestServer]: [++++++                                          ]
[04:05:43] [Server thread/INFO] [minecraft/GameTestServer]: [++++++                                          ]
[04:05:43] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 1 at (9.5, -60.0, 1.5)
[04:05:43] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[04:05:43] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 2 at (-5.5, -60.0, -7.5)
[04:05:43] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[04:05:43] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlySideStoreCombined:0' (1 tests)...
[04:05:43] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++                                         ]
[04:05:43] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedAnvilNbt:0' (3 tests)...
[04:05:44] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++                                        ]
[04:05:44] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++                                        ]
[04:05:44] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedPoiMetadata:0' (1 tests)...
[04:05:44] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++                                     ]
[04:05:44] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyChunkMapMutation:0' (1 tests)...
[04:05:44] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++                                    ]
[04:05:44] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'defaultBatch:0' (12 tests)...
[04:05:44] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++                                   ]
[04:05:44] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 4 at (0.5, -60.0, 1.5)
[04:05:44] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[04:05:44] [Server thread/INFO] [LSS/]: LSS handshake received from test-mock-player (protocol v20, capabilities=0)
[04:05:44] [Server thread/INFO] [LSS/]: Player test-mock-player has no LOD consumer (caps=0), skipping LOD registration
[04:05:44] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 5 at (-5.5, -60.0, 0.5)
[04:05:44] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[04:05:44] [Server thread/INFO] [LSS/]: LSS handshake received from test-mock-player (protocol v20, capabilities=1)
[04:05:44] [Server thread/INFO] [LSS/]: Player test-mock-player registered for LSS LOD request processing (caps=1)
[04:05:44] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 6 at (-8.5, -60.0, 2.5)
[04:05:44] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[04:05:44] [Server thread/INFO] [LSS/]: LSS handshake received from test-mock-player (protocol v9999, capabilities=1)
[04:05:44] [Server thread/WARN] [LSS/]: Player test-mock-player has incompatible LSS protocol version 9999 (server: 20), skipping LOD distribution
[04:05:44] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++  ++++++  +                       ]
[04:05:45] [Server thread/WARN] [LSS/]: Auxiliary snapshot eligibility inspection failed; normal LOD delivery continues without archiving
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
[04:05:48] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedEntityMetadata:0' (1 tests)...
[04:05:48] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++                       ]
[04:05:48] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlySideStoreLifecycle:0' (1 tests)...
[04:05:48] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++                      ]
[04:05:48] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++                      ]
[04:05:48] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyCoordinatedRemoval:0' (1 tests)...
[04:05:48] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++                     ]
[04:05:48] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyEntityStored:0' (1 tests)...
[04:05:48] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++                    ]
[04:05:48] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyOfflineInspectionSession:0' (1 tests)...
[04:05:48] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++                   ]
[04:05:48] [Server thread/WARN] [minecraft/RegionFile]: Region file /tmp/lss-offline-inspection-staging-1016716939524764944/.lss-offline-stage-13761739158273547735/region/r.0.0.mca has truncated header: 1
[04:05:49] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyEntityMutation:0' (1 tests)...
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++                  ]
[04:05:49] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyEntityWorkerGate:0' (1 tests)...
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++++                 ]
[04:05:49] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedAnvilPayload:0' (4 tests)...
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++                ]
[04:05:49] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyPoiWorkerGate:0' (1 tests)...
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++            ]
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++            ]
[04:05:49] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyBroadcast:0' (1 tests)...
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++++++++++           ]
[04:05:49] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyLiveChunkMapRemoval:0' (1 tests)...
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++++          ]
[04:05:49] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyEntityAdmission:0' (1 tests)...
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++++++++++++         ]
[04:05:49] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStorage:0' (6 tests)...
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++++++        ]
[04:05:49] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyOfflineWorldSessionLease:0' (1 tests)...
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++++++++++++  ]
[04:05:49] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyTicketMutation:0' (1 tests)...
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++++++++++++++++++++ ]
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++++++++++++++]
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: ========= 48 GAME TESTS COMPLETE IN 7.719 s ======================
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: All 48 required tests passed :)
[04:05:49] [Server thread/INFO] [minecraft/GameTestServer]: ====================================================
[04:05:49] [Server thread/INFO] [LSS/]: Stopping LSS LOD generation admissions before final world save
[04:05:49] [Server thread/INFO] [minecraft/MinecraftServer]: Stopping server
[04:05:49] [Server thread/INFO] [minecraft/MinecraftServer]: Saving players
[04:05:49] [Server thread/INFO] [minecraft/ServerGamePacketListenerImpl]: test-mock-player lost connection: Server closed
[04:05:49] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player left the game
[04:05:50] [Server thread/INFO] [minecraft/ServerGamePacketListenerImpl]: test-mock-player lost connection: Server closed
[04:05:50] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player left the game
[04:05:50] [Server thread/INFO] [minecraft/ServerGamePacketListenerImpl]: test-mock-player lost connection: Server closed
[04:05:50] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player left the game
[04:05:50] [Server thread/INFO] [minecraft/MinecraftServer]: Saving worlds
[04:05:50] [Server thread/INFO] [minecraft/MinecraftServer]: Saving chunks for level 'ServerLevel[Test Level]'/minecraft:overworld

> Task :common:test

> Task :neoforge:runGameTestServer
[04:05:53] [Server thread/INFO] [minecraft/MinecraftServer]: Saving chunks for level 'ServerLevel[Test Level]'/minecraft:the_nether
[04:05:53] [Server thread/INFO] [minecraft/MinecraftServer]: Saving chunks for level 'ServerLevel[Test Level]'/minecraft:the_end
[04:05:53] [Server thread/INFO] [minecraft/MinecraftServer]: ThreadedAnvilChunkStorage (world): All chunks are saved
[04:05:53] [Server thread/INFO] [minecraft/MinecraftServer]: ThreadedAnvilChunkStorage (DIM-1): All chunks are saved
[04:05:53] [Server thread/INFO] [minecraft/MinecraftServer]: ThreadedAnvilChunkStorage (DIM1): All chunks are saved
[04:05:53] [Server thread/INFO] [minecraft/MinecraftServer]: ThreadedAnvilChunkStorage: All dimensions are saved
[04:05:53] [Server thread/INFO] [LSS/]: Stopping LSS LOD request processing service
[04:05:53] [LSS Store Backfill/INFO] [LSS/]: Store backfill stopped: 3 regions, 0 deposited, 1198 skipped, 0 errors, 0 pauses
[04:05:53] [Server thread/INFO] [minecraft/GameTestServer]: Game test server shutting down

> Task :neoforge:assemble
> Task :neoforge:vssJar
> Task :neoforge:check
> Task :neoforge:build

[Incubating] Problems report is available at: file:///home/wdzizon/lod-server-support-lod-only/build/reports/problems/problems-report.html

Deprecated Gradle features were used in this build, making it incompatible with Gradle 10.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

For more on this, please refer to https://docs.gradle.org/9.5.1/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.

BUILD SUCCESSFUL in 2m 47s
25 actionable tasks: 11 executed, 14 up-to-date
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ cd ~/lod-server-support-lod-only &&
> git pull --ff-only origin feat/lod-only-preservation-1.21.1 &&
> git log -1 --oneline &&
> ./gradlew --console=plain :common:test :neoforge:test :neoforge:compileGametestJava :neoforge:runGameTestServer :neoforge:build
From https://github.com/WDzizon/lod-server-support-lod-only
 * branch                feat/lod-only-preservation-1.21.1 -> FETCH_HEAD
Already up to date.
4d8899901 (HEAD -> feat/lod-only-preservation-1.21.1, origin/feat/lod-only-preservation-1.21.1) Cover duplicate and second positive visit keys in batch test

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
> Task :neoforge:compileJava UP-TO-DATE
> Task :neoforge:processResources UP-TO-DATE
> Task :neoforge:classes UP-TO-DATE
> Task :neoforge:jarJar NO-SOURCE
> Task :neoforge:jar SKIPPED
> Task :neoforge:generateJarJarMetadata UP-TO-DATE
> Task :neoforge:shadowJar UP-TO-DATE
> Task :neoforge:compileTestJava UP-TO-DATE
> Task :neoforge:processTestResources NO-SOURCE
> Task :neoforge:testClasses UP-TO-DATE
> Task :neoforge:test UP-TO-DATE
> Task :neoforge:compileGametestJava UP-TO-DATE
> Task :neoforge:processGametestResources UP-TO-DATE
> Task :neoforge:gametestClasses UP-TO-DATE
> Task :neoforge:downloadAssets UP-TO-DATE
> Task :neoforge:writeGameTestServerLegacyClasspath UP-TO-DATE
> Task :neoforge:prepareGameTestServerRun UP-TO-DATE

> Task :neoforge:runGameTestServer
WARN StatusConsoleListener Advanced terminal features are not available in this environment
[04:09:41] [main/INFO] [cp.mo.mo.Launcher/MODLAUNCHER]: ModLauncher running: args [--launchTarget, forgeserverdev, --gameDir, ., --fml.fmlVersion, 4.0.45, --fml.mcVersion, 1.21.1, --fml.neoForgeVersion, 21.1.267, --fml.neoFormVersion, 20240808.144430]
[04:09:41] [main/INFO] [cp.mo.mo.Launcher/MODLAUNCHER]: JVM identified as Ubuntu OpenJDK 64-Bit Server VM 21.0.13.1+2-1-24.04.1-Ubuntu
[04:09:41] [main/INFO] [cp.mo.mo.Launcher/MODLAUNCHER]: ModLauncher 11.0.5+main.901c6ea8 starting: java version 21.0.13.1 by Ubuntu; OS Linux arch amd64 version 6.18.40.1-microsoft-standard-WSL2
[04:09:41] [main/INFO] [ne.ne.fm.lo.ImmediateWindowHandler/]: ImmediateWindowProvider not loading because launch target is forgeserverdev
[04:09:41] [main/INFO] [mixin/]: SpongePowered MIXIN Subsystem Version=0.8.7 Source=union:/home/wdzizon/.gradle/caches/modules-2/files-2.1/net.fabricmc/sponge-mixin/0.16.4+mixin.0.8.7/26d01f0567ab46e9ca0d2ed89d0ecc11aadbd433/sponge-mixin-0.16.4+mixin.0.8.7.jar%2398!/ Service=ModLauncher Env=SERVER
[04:09:42] [main/INFO] [ne.ne.fm.lo.mo.lo.JarInJarDependencyLocator/]: Found 2 dependencies adding them to mods collection
[04:09:42] [main/INFO] [ne.ne.fm.lo.mo.ModDiscoverer/]:
     Mod List:
                Name Version (Mod Id)

                LOD Server Support 0.23.0 (lss)
                LSS NeoForge GameTests 1.0.0 (lsstest)
                Minecraft 1.21.1 (minecraft)
                NeoForge 21.1.267 (neoforge)
[04:09:42] [main/INFO] [mixin/]: Compatibility level set to JAVA_21
[04:09:42] [main/INFO] [cp.mo.mo.LaunchServiceHandler/MODLAUNCHER]: Launching target 'forgeserverdev' with arguments [--gameDir, .]
[04:09:43] [main/INFO] [MixinExtras|Service/]: Initializing MixinExtras via com.llamalad7.mixinextras.service.MixinExtrasServiceImpl(version=0.5.5).
[04:09:49] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, location] and [teleport, destination] with inputs: [0.1 -0.5 .9, 0 0 0]
[04:09:49] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, location] and [teleport, targets] with inputs: [0.1 -0.5 .9, 0 0 0]
[04:09:49] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, destination] and [teleport, targets] with inputs: [Player, 0123, @e, dd12be42-52a9-4a91-a8a1-11c01849e498]
[04:09:49] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, targets] and [teleport, destination] with inputs: [Player, 0123, dd12be42-52a9-4a91-a8a1-11c01849e498]
[04:09:49] [main/WARN] [minecraft/Commands]: Ambiguity between arguments [teleport, targets, location] and [teleport, targets, destination] with inputs: [0.1 -0.5 .9, 0 0 0]
[04:09:49] [modloading-worker-0/INFO] [ne.ne.ne.co.NeoForgeMod/NEOFORGE-MOD]: NeoForge mod loading, version 21.1.267, for MC 1.21.1
[04:09:49] [main/INFO] [mojang/YggdrasilAuthenticationService]: Environment: Environment[sessionHost=https://sessionserver.mojang.com, servicesHost=https://api.minecraftservices.com, name=PROD]
[04:09:49] [main/WARN] [minecraft/VanillaPackResourcesBuilder]: Assets URL 'union:/home/wdzizon/lod-server-support-lod-only/neoforge/build/moddev/artifacts/neoforge-21.1.267.jar%23132!/assets/.mcassetsroot' uses unexpected schema
[04:09:49] [main/WARN] [minecraft/VanillaPackResourcesBuilder]: Assets URL 'union:/home/wdzizon/lod-server-support-lod-only/neoforge/build/moddev/artifacts/neoforge-21.1.267.jar%23132!/data/.mcassetsroot' uses unexpected schema
[04:09:49] [main/INFO] [ne.ne.ne.ga.GameTestHooks/]: Enabled Gametest Namespaces: [lsstest]
[04:09:50] [main/INFO] [minecraft/RecipeManager]: Loaded 1291 recipes
[04:09:50] [main/INFO] [minecraft/AdvancementTree]: Loaded 1400 advancements
[04:09:51] [Server thread/INFO] [minecraft/MinecraftServer]: Preparing start region for dimension minecraft:overworld
[04:09:51] [worldgen/INFO] [minecraft/LoggerChunkProgressListener]: Preparing spawn area: 2%
[04:09:51] [Server thread/INFO] [minecraft/LoggerChunkProgressListener]: Time elapsed: 167 ms
[04:09:51] [Server thread/INFO] [minecraft/GameTestServer]: Started game test server
[04:09:51] [Server thread/INFO] [ne.ne.ne.se.pe.PermissionAPI/]: Successfully initialized permission handler neoforge:default_handler
[04:09:52] [Server thread/INFO] [LSS/]: LOD-only durable archive ready: LOD-only archive: state=ready schema=2 queue=0/4096 visit_history=positive-only absence=unknown invalidations_pending=0 invalidation_jobs=0/0/0 invalidation_batches=0 archive_write_batches=0 invalidation_active=false invalidation_last_started_age_ms=-1 invalidation_last_completed_age_ms=-1 egress_invalidation_blocked=false egress_visit_publication_blocked=false archive_untrusted=false session_visits=0 session_visit_overflow=false session_invalidations=0 session_invalidation_overflow=false tracking_started_ms=1795892991989
[04:09:52] [Server thread/INFO] [LSS/]: Starting LSS LOD request processing service
[04:09:52] [Server thread/INFO] [LSS/]: LOD store active (driver=private/3.49.1.0). It stores served LOD bytes under <world>/lss-lod/ and, once fully warmed, occupies roughly as much space as the region files themselves. It is DERIVED data — deleting lss-lod/ is always safe. Set storage.lod_store.enabled to false and restart to disable; storage.lod_store.max_size_mib bounds its size after reload.
[04:09:52] [Server thread/INFO] [LSS/]: Effective config: useNbtTranscode=true, diskReaderThreads=3, useCompressedColumns=true, useBackgroundReadSplit=true, useSelectiveNbtParse=true, maxConcurrentDiskReads=2
[04:09:52] [LSS Store Backfill/INFO] [LSS/]: Store backfill: 100 region(s) to process, estimated ~60 MB of new deposits (uncapped)
[04:09:52] [Server thread/INFO] [LSS/]: Dirty content filter: seeded 49 already-loaded chunk(s)
[04:09:52] [Server thread/INFO] [minecraft/GameTestServer]: 48 tests are now running at position 8851471, -59, -8841833!
[04:09:52] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedAnvilBatchInspection:0' (1 tests)...
[04:09:52] [Server thread/INFO] [minecraft/GameTestServer]: [                                                ]
[04:09:53] [Server thread/INFO] [minecraft/GameTestServer]: [                                                ]
[04:09:53] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedAnvilMetadata:0' (4 tests)...
[04:09:53] [Server thread/INFO] [minecraft/GameTestServer]: [+                                               ]
[04:09:53] [Server thread/INFO] [minecraft/GameTestServer]: [+                                               ]
[04:09:53] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyPoiMutation:0' (1 tests)...
[04:09:53] [Server thread/INFO] [minecraft/GameTestServer]: [+++++                                           ]
[04:09:53] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyArchiveLifecycle:0' (1 tests)...
[04:09:53] [Server thread/INFO] [minecraft/GameTestServer]: [++++++                                          ]
[04:09:53] [Server thread/INFO] [minecraft/GameTestServer]: [++++++                                          ]
[04:09:53] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 1 at (5.5, -60.0, -9.5)
[04:09:53] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[04:09:53] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 2 at (5.5, -60.0, 7.5)
[04:09:53] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[04:09:54] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlySideStoreCombined:0' (1 tests)...
[04:09:54] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++                                         ]
[04:09:54] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedAnvilNbt:0' (3 tests)...
[04:09:54] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++                                        ]
[04:09:54] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedPoiMetadata:0' (1 tests)...
[04:09:54] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++                                     ]
[04:09:54] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyChunkMapMutation:0' (1 tests)...
[04:09:54] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++                                    ]
[04:09:54] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'defaultBatch:0' (12 tests)...
[04:09:54] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++                                   ]
[04:09:55] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++_                                ]
[04:09:57] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 4 at (5.5, -60.0, 5.5)
[04:09:57] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[04:09:57] [Server thread/INFO] [LSS/]: LSS handshake received from test-mock-player (protocol v20, capabilities=0)
[04:09:57] [Server thread/INFO] [LSS/]: Player test-mock-player has no LOD consumer (caps=0), skipping LOD registration
[04:09:57] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 5 at (7.5, -60.0, 10.5)
[04:09:57] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[04:09:57] [Server thread/INFO] [LSS/]: LSS handshake received from test-mock-player (protocol v20, capabilities=1)
[04:09:57] [Server thread/INFO] [LSS/]: Player test-mock-player registered for LSS LOD request processing (caps=1)
[04:09:57] [Server thread/INFO] [minecraft/PlayerList]: test-mock-player[embedded] logged in with entity id 6 at (10.5, -60.0, -0.5)
[04:09:57] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player joined the game
[04:09:57] [Server thread/INFO] [LSS/]: LSS handshake received from test-mock-player (protocol v9999, capabilities=1)
[04:09:57] [Server thread/WARN] [LSS/]: Player test-mock-player has incompatible LSS protocol version 9999 (server: 20), skipping LOD distribution
[04:09:57] [Server thread/WARN] [LSS/]: Auxiliary snapshot eligibility inspection failed; normal LOD delivery continues without archiving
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
[04:09:57] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedEntityMetadata:0' (1 tests)...
[04:09:57] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++                       ]
[04:09:57] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlySideStoreLifecycle:0' (1 tests)...
[04:09:57] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++                      ]
[04:09:57] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyCoordinatedRemoval:0' (1 tests)...
[04:09:57] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++                     ]
[04:09:57] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyEntityStored:0' (1 tests)...
[04:09:57] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++                    ]
[04:09:57] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyOfflineInspectionSession:0' (1 tests)...
[04:09:57] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++                   ]
[04:09:58] [Server thread/WARN] [minecraft/RegionFile]: Region file /tmp/lss-offline-inspection-staging-16757228269861746338/.lss-offline-stage-1427781367266493104/region/r.0.0.mca has truncated header: 1
[04:09:58] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyEntityMutation:0' (1 tests)...
[04:09:58] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++                  ]
[04:09:58] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyEntityWorkerGate:0' (1 tests)...
[04:09:58] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++++                 ]
[04:09:58] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStagedAnvilPayload:0' (4 tests)...
[04:09:58] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++                ]
[04:09:58] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++                ]
[04:09:58] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyPoiWorkerGate:0' (1 tests)...
[04:09:58] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++            ]
[04:09:58] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyBroadcast:0' (1 tests)...
[04:09:58] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++++++++++           ]
[04:09:58] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyLiveChunkMapRemoval:0' (1 tests)...
[04:09:58] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++++          ]
[04:09:58] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++++          ]
[04:09:58] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyEntityAdmission:0' (1 tests)...
[04:09:58] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++++++++++++         ]
[04:09:58] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyStorage:0' (6 tests)...
[04:09:58] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++++++        ]
[04:09:59] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyOfflineWorldSessionLease:0' (1 tests)...
[04:09:59] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++++++++++++  ]
[04:09:59] [Server thread/INFO] [minecraft/GameTestRunner]: Running test batch 'lodOnlyTicketMutation:0' (1 tests)...
[04:09:59] [Server thread/INFO] [minecraft/GameTestServer]: [+++++++++++++++++++++++++++++++++++++++++++++++ ]
[04:09:59] [Server thread/INFO] [minecraft/GameTestServer]: [++++++++++++++++++++++++++++++++++++++++++++++++]
[04:09:59] [Server thread/INFO] [minecraft/GameTestServer]: ========= 48 GAME TESTS COMPLETE IN 7.360 s ======================
[04:09:59] [Server thread/INFO] [minecraft/GameTestServer]: All 48 required tests passed :)
[04:09:59] [Server thread/INFO] [minecraft/GameTestServer]: ====================================================
[04:09:59] [Server thread/INFO] [LSS/]: Stopping LSS LOD generation admissions before final world save
[04:09:59] [Server thread/INFO] [minecraft/MinecraftServer]: Stopping server
[04:09:59] [Server thread/INFO] [minecraft/MinecraftServer]: Saving players
[04:09:59] [Server thread/INFO] [minecraft/ServerGamePacketListenerImpl]: test-mock-player lost connection: Server closed
[04:09:59] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player left the game
[04:09:59] [Server thread/INFO] [minecraft/ServerGamePacketListenerImpl]: test-mock-player lost connection: Server closed
[04:09:59] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player left the game
[04:09:59] [Server thread/INFO] [minecraft/ServerGamePacketListenerImpl]: test-mock-player lost connection: Server closed
[04:09:59] [Server thread/INFO] [minecraft/MinecraftServer]: test-mock-player left the game
[04:09:59] [Server thread/INFO] [minecraft/MinecraftServer]: Saving worlds
[04:09:59] [Server thread/INFO] [minecraft/MinecraftServer]: Saving chunks for level 'ServerLevel[Test Level]'/minecraft:overworld
[04:10:02] [Server thread/INFO] [minecraft/MinecraftServer]: Saving chunks for level 'ServerLevel[Test Level]'/minecraft:the_nether
[04:10:02] [Server thread/INFO] [minecraft/MinecraftServer]: Saving chunks for level 'ServerLevel[Test Level]'/minecraft:the_end
[04:10:02] [Server thread/INFO] [minecraft/MinecraftServer]: ThreadedAnvilChunkStorage (world): All chunks are saved
[04:10:02] [Server thread/INFO] [minecraft/MinecraftServer]: ThreadedAnvilChunkStorage (DIM-1): All chunks are saved
[04:10:02] [Server thread/INFO] [minecraft/MinecraftServer]: ThreadedAnvilChunkStorage (DIM1): All chunks are saved
[04:10:02] [Server thread/INFO] [minecraft/MinecraftServer]: ThreadedAnvilChunkStorage: All dimensions are saved
[04:10:02] [Server thread/INFO] [LSS/]: Stopping LSS LOD request processing service
[04:10:02] [LSS Store Backfill/INFO] [LSS/]: Store backfill stopped: 9 regions, 91 deposited, 1905 skipped, 0 errors, 1 pauses
[04:10:02] [Server thread/INFO] [minecraft/GameTestServer]: Game test server shutting down

> Task :neoforge:assemble UP-TO-DATE
> Task :neoforge:check UP-TO-DATE
> Task :neoforge:vssJar UP-TO-DATE
> Task :neoforge:build UP-TO-DATE

[Incubating] Problems report is available at: file:///home/wdzizon/lod-server-support-lod-only/build/reports/problems/problems-report.html

Deprecated Gradle features were used in this build, making it incompatible with Gradle 10.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

For more on this, please refer to https://docs.gradle.org/9.5.1/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.

BUILD SUCCESSFUL in 23s
25 actionable tasks: 1 executed, 24 up-to-date
