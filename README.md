wdzizon@DESKTOP-LS6DH9N:~$ set -euo pipefail
wdzizon@DESKTOP-LS6DH9N:~$
wdzizon@DESKTOP-LS6DH9N:~$ cd ~/lod-server-support-lod-only &&
> git pull --ff-only origin feat/lod-only-preservation-1.21.1
From https://github.com/WDzizon/lod-server-support-lod-only
 * branch                feat/lod-only-preservation-1.21.1 -> FETCH_HEAD
Already up to date.
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ echo

wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ echo "===== 최신 커밋 확인 ====="
===== 최신 커밋 확인 =====
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ git rev-parse HEAD
cd7a99e6b6ff6d5c6a9d73dea5b78ba35be3d8a9
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ WORLD="$HOME/lss-offline-preflight-20261129/world-lss-shutdown-test-20261126"
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ STAGING="$HOME/lss-offline-preflight-20261129/staging-parent"
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ test -d "$WORLD"
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ test -d "$STAGING"
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ echo

wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ echo "===== 이전 임시 검사 자료 확인 ====="
===== 이전 임시 검사 자료 확인 =====
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ LEFTOVERS=$(find "$STAGING" -mindepth 1 -maxdepth 1 \
>   -type d \( -name '.lss-offline-stage-*' \
>   -o -name '.lss-offline-index-*' \) -print)
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ if [ -n "$LEFTOVERS" ]; then
>     echo "임시 검사 폴더가 남아 있습니다."
>     printf '%s\n' "$LEFTOVERS"
>     exit 1
> fi
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ echo "CLEAN: 이전 검사 자료가 정리되었습니다."
CLEAN: 이전 검사 자료가 정리되었습니다.
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ echo

wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ echo "===== 읽기 전용 오프라인 검사 ====="
===== 읽기 전용 오프라인 검사 =====
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$
wdzizon@DESKTOP-LS6DH9N:~/lod-server-support-lod-only$ ./gradlew --console=plain :neoforge:runLodOnlyOfflineScan \
>   -Plss.offline.world="$WORLD" \
>   -Plss.offline.staging="$STAGING"
Starting a Gradle Daemon, 1 incompatible and 1 stopped Daemons could not be reused, use --status for details

> Configure project :fabric
Fabric Loom: 1.17.13

> Configure project :sponge
SpongePowered Plugin 'GRADLE' Toolset Version '2.3.0'
SpongePowered Vanilla 'GRADLE' Toolset Version '0.2.2'
Targeting Minecraft '1.21.1' on a 'SERVER' platform

> Task :common:compileJava UP-TO-DATE
> Task :common:compileSqliteBridgeJava UP-TO-DATE
> Task :common:generateSqliteRuntime UP-TO-DATE
> Task :common:processResources UP-TO-DATE
> Task :common:classes UP-TO-DATE
> Task :common:shadowJar UP-TO-DATE
> Task :neoforge:createMinecraftArtifacts UP-TO-DATE
> Task :neoforge:compileJava UP-TO-DATE
> Task :neoforge:processResources UP-TO-DATE
> Task :neoforge:classes UP-TO-DATE
> Task :neoforge:compileGametestJava UP-TO-DATE
> Task :neoforge:processGametestResources UP-TO-DATE
> Task :neoforge:gametestClasses UP-TO-DATE

> Task :neoforge:runLodOnlyOfflineScan
LSS LOD-only offline preflight
mode=READ_ONLY
world=/home/wdzizon/lss-offline-preflight-20261129/world-lss-shutdown-test-20261126
archive=/home/wdzizon/lss-offline-preflight-20261129/world-lss-shutdown-test-20261126/lss-lod-only
staging_parent=/home/wdzizon/lss-offline-preflight-20261129/staging-parent
server_must_be_stopped=true
chunk_removal=DISABLED
candidate_manifest=NOT_CREATED
archive_status=CLEAN_AND_SCHEMA_VALID
archive_detail=SQLite integrity and the exact supported archive schema are valid; positive-only visit history is incomplete
visit_history_coverage=INCOMPLETE
scan_status=READ_ONLY_COMPLETE
dimension_count=3
world_directories_visited=16
world_files_visited=597
world_bytes_accounted=1567124913
standard_roots_complete=true
opaque_top_level_directory_count=6
opaque_root=advancements,directories=1,files=2,bytes=2040,fingerprint=1b1590f312bf43cb4da0779b12da5c63158c1f4afdc89766de69e47855fc1465
opaque_root=data,directories=1,files=4,bytes=626051,fingerprint=c4e1fb11ebd2d657e25ab8fbead54606317445b1cbdebb0dd98537dcfb4e37dc
opaque_root=datapacks,directories=1,files=0,bytes=0,fingerprint=4e423b20c53799a1a9da977b615b4a8298089a07b5dc7ddd445eafc8ab8ec046
opaque_root=playerdata,directories=1,files=4,bytes=3690,fingerprint=6078071624c094177d5d7fb1e4f6047716c506707f522fe456597fe6ed9a3bc5
opaque_root=serverconfig,directories=1,files=1,bytes=469,fingerprint=ba0e909f6c357d0251bf49bbccaa09049dc48b6afe2d1d5a3c867734e9801bb6
opaque_root=stats,directories=1,files=2,bytes=770,fingerprint=4c6a1d91d54de588e2cf0441ca9d1e9059c4081157b898f2153affb23e543da7
opaque_dimension_data_directory_count=2
opaque_dimension_data=DIM-1/data,directories=1,files=2,bytes=138,fingerprint=38e84aacc5c9fbe05a871a83f53dbc3af5f4d85562efc457f6953b19f72e9307
opaque_dimension_data=DIM1/data,directories=1,files=2,bytes=138,fingerprint=31d29a627556398e6f29d6462292108a7717b8303b0bc20eda6689dbc8600d0e
staged_storage_root_count=3
staged_file_count=577
staged_bytes=1566488252
anvil_region_count=577
anvil_chunk_entry_count=164284
anvil_unpadded_region_count=69
anvil_zero_byte_region_count=84
metadata_preserve_count=93019
metadata_no_local_signal_count=71265
metadata_empty_side_store_entry_count=0
metadata_unknown_preserve_count=0
scan_index_entry_count=164284
scan_index_bytes=61693952
terrain_chunk_count=155804
preserve_protected_area=30287
preserve_player_visit=3857
preserve_terrain_data=65165
preserve_poi_data=0
preserve_persisted_entities=2410
unknown_dimension=0
unknown_metadata=0
unknown_side_store_coverage=0
unknown_visit_history=54085
unmatched_poi_entries=0
unmatched_entity_entries=0
global_removal_blocker_opaque_world_data=true
global_removal_blocker_positive_only_visit_history=true
global_removal_blocker_unknown_chunk_evidence=true
global_removal_blocker_unpadded_region_files=true
chunk_removal=DISABLED
candidate_manifest=NOT_CREATED

BUILD SUCCESSFUL in 7m 52s
11 actionable tasks: 1 executed, 10 up-to-date
Consider enabling configuration cache to speed up this build: https://docs.gradle.org/9.5.1/userguide/configuration_cache_enabling.html
