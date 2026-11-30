wdzizon@DESKTOP-LS6DH9N:~$ set -euo pipefail
wdzizon@DESKTOP-LS6DH9N:~$
wdzizon@DESKTOP-LS6DH9N:~$ WORLD="$HOME/lss-offline-preflight-20261129/world-lss-shutdown-test-20261126"
wdzizon@DESKTOP-LS6DH9N:~$
wdzizon@DESKTOP-LS6DH9N:~$ python3 - "$WORLD" <<'PY'
> import gzip
ed)) as stre> import io
> import json
> import pathlib
> import struct
> import sys
>
> WORLD = pathlib.Path(sys.argv[1])
  raise> MAX_FILE = 16 * 1024 * 1024
> MAX_TAGS = 200_000
> MAX_DEPTH = 64
      comp>
> TYPES = {
">     0: "END", 1: "BYTE", 2: "SHORT", 3: "INT", 4: "LONG",
>     5: "FLOAT", 6: "DOUBLE", 7: "BYTE_ARRAY", 8: "STRING",
>     9: "LIST", 10: "COMPOUND", 11: "INT_ARRAY", 12: "LONG_ARRAY",
> }
>
> class Reader:
>     def __init__(self, data):
>         self.data = data
>         self.pos = 0
o>         self.tags = 0
>
>     def take(self, n):
>         if n < 0 or n > MAX_FILE or self.pos + n > len(self.data):
>             raise ValueError("파일 길이 또는 데이터 경계가 올바르지 않습니다.")
>         result = self.data[self.pos:self.pos+n]
>         self.pos += n
>         return result
urn>
>     def u8(self):
>         return self.take(1)[0]
>
>     def i16(self):
>         return struct.unpack(">h", self.take(2))[0]
>
>     def u16(self):
}
  >         return struct.unpack(">H", self.take(2))[0]
f >
>     def i32(self):
>         return struct.unpack(">i", self.take(4))[0]
>
!>     def i64(self):
>         return struct.unpack(">q", self.take(8))[0]
>
>     def string(self):
>         n = self.u16()
>         return self.take(n).decode("utf-8", errors="replace")
>
>     def payload(self, tag, depth=0, capture=True):
>         self.tags += 1
>         if self.tags > MAX_TAGS or depth > MAX_DEPTH:
>             raise ValueError("NBT 복잡도 제한을 초과했습니다.")
>
>         name = TYPES.get(tag)
>         if name is None or tag == 0:
>             raise ValueError("알 수 없는 NBT 태그입니다.")
>
s>         if tag == 1:
(>             self.take(1)
>         elif tag == 2:
>             self.take(2)
>         elif tag in (3, 5):
>             self.take(4)
>         elif tag in (4, 6):
>             self.take(8)
u>         elif tag == 7:
a>             n = self.i32()
i>             if n < 0:
e>                 raise ValueError("잘못된 BYTE_ARRAY 길이")
>             self.take(n)
1>         elif tag == 8:
rai>             self.string()
>         elif tag == 11:
    >             n = self.i32()
>             if n < 0 or n > MAX_TAGS:
>                 raise ValueError("잘못된 INT_ARRAY 길이")
>             self.take(n * 4)
>         elif tag == 12:
 >             n = self.i32()

   >             if n < 0 or n > MAX_TAGS:
>                 raise ValueError("잘못된 LONG_ARRAY 길이")
>             self.take(n * 8)
 >         elif tag == 9:
>             element_type = self.u8()
>             count = self.i32()
>             if element_type not in TYPES or element_type == 0:
>                 if count != 0:
>                     raise ValueError("잘못된 LIST 원소 유형")
>             if count < 0 or count > MAX_TAGS:
>                 raise ValueError("잘못된 LIST 길이")
>             sample = None
 >             for i in range(count):
>                 item = self.payload(
>                     element_type, depth + 1,
>                     capture and depth < 6 and i == 0
>                 )
 >                 if i == 0:
>                     sample = item
>             if capture:
m>                 return {"type": "LIST", "element": TYPES.get(element_type),
>                         "count": count, "first_item_shape": sample}
>         elif tag == 10:
>             fields = []
>             while True:
>                 child_type = self.u8()
>                 if child_type == 0:
>                     break
in",
    >                 if child_type not in TYPES:
>                     raise ValueError("알 수 없는 COMPOUND 필드 유형")
>                 key = self.string()
>                 child = self.payload(
>                     child_type, depth + 1, capture and depth < 6
>                 )
>                 if capture and depth < 6:
>                     fields.append({"field": key, "shape": child})
>             if capture:
>                 return {"type": "COMPOUND", "fields": fields}
>
>         return {"type": name} if capture else None
>
 >
> def read_nbt(path):
>     compressed = path.read_bytes()
>     if len(compressed) > MAX_FILE:
 for p in >         raise ValueError("압축 파일이 크기 제한을 초과했습니다.")
>
>     if compressed.startswith(b"\x1f\x8b"):
>         with gzip.GzipFile(fileobj=io.BytesIO(compressed)) as stream:
"\n-->             raw = stream.read(MAX_FILE + 1)
>         if len(raw) > MAX_FILE:
NG")
  >             raise ValueError("압축 해제 크기 제한 초과")
am>         compression = "GZIP"
 >     else:
>         raw = compressed
>         compression = "RAW"
>
>     reader = Reader(raw)

>     root_type = reader.u8()
>     if root_type != 10:
>         raise ValueError("NBT 루트가 COMPOUND가 아닙니다.")
>     root_name = reader.string()
f >     shape = reader.payload(root_type)
e.>     if reader.pos != len(raw):
>         raise ValueError("NBT 끝에 해석되지 않은 데이터가 남았습니다.")
>     return compression, root_name, shape, len(raw)
>
>
  > def inspect_json(path):
e>     obj = json.loads(path.read_text(encoding="utf-8"))
s(s>     if isinstance(obj, dict):
>         return {"root": "OBJECT", "keys": sorted(map(str, obj.keys()))}
>     if isinstance(obj, list):
>         return {"root": "ARRAY", "count": len(obj)}
>     return {"root": type(obj).__name__.upper()}
 =>
>
> def read_java_utf(stream):
>     raw_len = stream.read(2)
>     if len(raw_len) != 2:
>         raise ValueError("문자열 길이 누락")
>     n = struct.unpack(">H", raw_len)[0]
>     raw = stream.read(n)
>     if len(raw) != n:
>         raise ValueError("문자열 데이터 잘림")
>     return raw.decode("utf-8", errors="strict")
>
>
> def inspect_lss_timestamps(path):
>     data = path.read_bytes()
>     stream = io.BytesIO(data)
>
>     def read_exact(n):
>         b = stream.read(n)
>         if len(b) != n:
>             raise ValueError("타임스탬프 데이터가 잘렸습니다.")
>         return b
>
>     version, = struct.unpack(">i", read_exact(4))
>     dimensions, = struct.unpack(">i", read_exact(4))
>     if dimensions < 0 or dimensions > 4096:
>         raise ValueError("잘못된 차원 개수")
>
>     result = []
>     for _ in range(dimensions):
>         dim = read_java_utf(stream)
>         count, = struct.unpack(">i", read_exact(4))
>         if count < 0 or count > 100_000:
>             raise ValueError("잘못된 타일 개수")
>
>         live_total = 0
>         for _ in range(count):
>             read_exact(8)  # 지역 좌표 키: 값은 출력하지 않음
>             live, = struct.unpack(">i", read_exact(4))
>             if version == 2:
>                 slots = struct.unpack(">1024i", read_exact(4096))
>                 actual = sum(1 for x in slots if x != 0)
>                 if live < 1 or live > 1024 or actual != live:
>                     raise ValueError("타임스탬프 타일의 개수 검증 실패")
>                 live_total += actual
>             elif version == 1:
>                 if live < 0 or live > 100_000:
>                     raise ValueError("잘못된 구버전 항목 개수")
>                 read_exact(live * 8)  # 타임스탬프 값은 출력하지 않음
>                 live_total += live
>             else:
>                 raise ValueError("지원하지 않는 LSS 타임스탬프 버전")
>
>         result.append({
>             "dimension": dim,
>             "region_tiles": count,
>             "timestamp_entries": live_total,
>         })
>
>     if stream.read(1):
>         raise ValueError("파일 끝에 추가 데이터가 남아 있습니다.")
>
>     return {"format_version": version, "dimensions": result,
>             "file_bytes": len(data), "integrity": "STRUCTURE_OK"}
>
>
> files = [
>     "data/lss-timestamps.bin",
>     "data/neoforge_data_attachments.dat",
>     "data/raids.dat",
>     "data/random_sequences.dat",
>     "DIM-1/data/neoforge_data_attachments.dat",
>     "DIM-1/data/raids.dat",
>     "DIM1/data/neoforge_data_attachments.dat",
>     "DIM1/data/raids_end.dat",
> ]
>
> files += [
>     str(p.relative_to(WORLD))
>     for p in sorted((WORLD / "playerdata").glob("*.dat"))
> ]
>
> files += [
>     str(p.relative_to(WORLD))
>     for p in sorted((WORLD / "playerdata").glob("*.dat_old"))
> ]
>
> files += [
>     str(p.relative_to(WORLD))
>     for p in sorted((WORLD / "advancements").glob("*.json"))
> ]
>
> files += [
>     str(p.relative_to(WORLD))
>     for p in sorted((WORLD / "stats").glob("*.json"))
> ]
>
> print("===== 구조 전용 읽기 검사 (파일 값은 출력하지 않음) =====")
>
> for relative in files:
>     path = WORLD / relative
>     print("\n---", relative, "---")
>
>     if not path.is_file():
>         print("MISSING")
>         continue
>
>     try:
>         if relative.endswith("lss-timestamps.bin"):
>             result = inspect_lss_timestamps(path)
>             print(json.dumps(result, ensure_ascii=False))
>         elif relative.endswith(".json"):
>             result = inspect_json(path)
>             print(json.dumps(result, ensure_ascii=False))
>         elif relative.endswith(".dat") or relative.endswith(".dat_old"):
>             compression, root_name, shape, raw_bytes = read_nbt(path)
>             print("compression=", compression, "root_name=", repr(root_name),
>                   "uncompressed_bytes=", raw_bytes)
>             print(json.dumps(shape, ensure_ascii=False))
>         else:
>             print("UNKNOWN_FORMAT")
>     except Exception as exc:
>         print("INSPECTION_FAILED:", type(exc).__name__, str(exc))
>
> print("\n===== 검사 종료: 원본 파일 변경 없음 =====")
> PY
===== 구조 전용 읽기 검사 (파일 값은 출력하지 않음) =====

--- data/lss-timestamps.bin ---
{"format_version": 2, "dimensions": [{"dimension": "minecraft:overworld", "region_tiles": 152, "timestamp_entries": 116146}], "file_bytes": 624449, "integrity": "STRUCTURE_OK"}

--- data/neoforge_data_attachments.dat ---
compression= GZIP root_name= '' uncompressed_bytes= 30
{"type": "COMPOUND", "fields": [{"field": "data", "shape": {"type": "COMPOUND", "fields": []}}, {"field": "DataVersion", "shape": {"type": "INT"}}]}

--- data/raids.dat ---
compression= GZIP root_name= '' uncompressed_bytes= 76
{"type": "COMPOUND", "fields": [{"field": "data", "shape": {"type": "COMPOUND", "fields": [{"field": "Raids", "shape": {"type": "LIST", "element": "END", "count": 0, "first_item_shape": null}}, {"field": "NextAvailableID", "shape": {"type": "INT"}}, {"field": "Tick", "shape": {"type": "INT"}}]}}, {"field": "DataVersion", "shape": {"type": "INT"}}]}

--- data/random_sequences.dat ---
compression= GZIP root_name= '' uncompressed_bytes= 2953
{"type": "COMPOUND", "fields": [{"field": "data", "shape": {"type": "COMPOUND", "fields": [{"field": "salt", "shape": {"type": "INT"}}, {"field": "sequences", "shape": {"type": "COMPOUND", "fields": [{"field": "minecraft:blocks/dead_bush", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/fire", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/birch_leaves", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/fern", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/snow", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/cave_vines", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/tall_seagrass", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/red_mushroom", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/tall_grass", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/oak_leaves", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/glow_squid", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/chicken", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/cobweb", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/flowering_azalea", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/iron_golem", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/dark_oak_leaves", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/zombie", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/zombie_villager", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/large_fern", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/spruce_leaves", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/brown_mushroom", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/rabbit", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/short_grass", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/dandelion", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/sugar_cane", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/glow_lichen", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/vine", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/torch", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/pig", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/skeleton", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/sheep/gray", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/squid", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/seagrass", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/sheep/white", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/kelp", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/phantom", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/moss_carpet", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/azalea", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/villager", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/stray", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/spider", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/sheep/brown", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/rail", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/poppy", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/sheep/black", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:entities/bat", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/kelp_plant", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}, {"field": "minecraft:blocks/cave_vines_plant", "shape": {"type": "COMPOUND", "fields": [{"field": "source", "shape": {"type": "LONG_ARRAY"}}]}}]}}, {"field": "include_world_seed", "shape": {"type": "BYTE"}}, {"field": "include_sequence_id", "shape": {"type": "BYTE"}}]}}, {"field": "DataVersion", "shape": {"type": "INT"}}]}

--- DIM-1/data/neoforge_data_attachments.dat ---
compression= GZIP root_name= '' uncompressed_bytes= 30
{"type": "COMPOUND", "fields": [{"field": "data", "shape": {"type": "COMPOUND", "fields": []}}, {"field": "DataVersion", "shape": {"type": "INT"}}]}

--- DIM-1/data/raids.dat ---
compression= GZIP root_name= '' uncompressed_bytes= 76
{"type": "COMPOUND", "fields": [{"field": "data", "shape": {"type": "COMPOUND", "fields": [{"field": "Raids", "shape": {"type": "LIST", "element": "END", "count": 0, "first_item_shape": null}}, {"field": "NextAvailableID", "shape": {"type": "INT"}}, {"field": "Tick", "shape": {"type": "INT"}}]}}, {"field": "DataVersion", "shape": {"type": "INT"}}]}

--- DIM1/data/neoforge_data_attachments.dat ---
compression= GZIP root_name= '' uncompressed_bytes= 30
{"type": "COMPOUND", "fields": [{"field": "data", "shape": {"type": "COMPOUND", "fields": []}}, {"field": "DataVersion", "shape": {"type": "INT"}}]}

--- DIM1/data/raids_end.dat ---
compression= GZIP root_name= '' uncompressed_bytes= 76
{"type": "COMPOUND", "fields": [{"field": "data", "shape": {"type": "COMPOUND", "fields": [{"field": "Raids", "shape": {"type": "LIST", "element": "END", "count": 0, "first_item_shape": null}}, {"field": "NextAvailableID", "shape": {"type": "INT"}}, {"field": "Tick", "shape": {"type": "INT"}}]}}, {"field": "DataVersion", "shape": {"type": "INT"}}]}

--- playerdata/292580fb-4402-4262-b7d4-8151cdf8e48c.dat ---
compression= GZIP root_name= '' uncompressed_bytes= 1530
{"type": "COMPOUND", "fields": [{"field": "Brain", "shape": {"type": "COMPOUND", "fields": [{"field": "memories", "shape": {"type": "COMPOUND", "fields": []}}]}}, {"field": "HurtByTimestamp", "shape": {"type": "INT"}}, {"field": "SleepTimer", "shape": {"type": "SHORT"}}, {"field": "Invulnerable", "shape": {"type": "BYTE"}}, {"field": "FallFlying", "shape": {"type": "BYTE"}}, {"field": "PortalCooldown", "shape": {"type": "INT"}}, {"field": "AbsorptionAmount", "shape": {"type": "FLOAT"}}, {"field": "abilities", "shape": {"type": "COMPOUND", "fields": [{"field": "invulnerable", "shape": {"type": "BYTE"}}, {"field": "mayfly", "shape": {"type": "BYTE"}}, {"field": "instabuild", "shape": {"type": "BYTE"}}, {"field": "walkSpeed", "shape": {"type": "FLOAT"}}, {"field": "mayBuild", "shape": {"type": "BYTE"}}, {"field": "flying", "shape": {"type": "BYTE"}}, {"field": "flySpeed", "shape": {"type": "FLOAT"}}]}}, {"field": "FallDistance", "shape": {"type": "FLOAT"}}, {"field": "recipeBook", "shape": {"type": "COMPOUND", "fields": [{"field": "recipes", "shape": {"type": "LIST", "element": "STRING", "count": 1, "first_item_shape": {"type": "STRING"}}}, {"field": "isBlastingFurnaceFilteringCraftable", "shape": {"type": "BYTE"}}, {"field": "isSmokerGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isFilteringCraftable", "shape": {"type": "BYTE"}}, {"field": "toBeDisplayed", "shape": {"type": "LIST", "element": "STRING", "count": 1, "first_item_shape": {"type": "STRING"}}}, {"field": "isFurnaceGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isFurnaceFilteringCraftable", "shape": {"type": "BYTE"}}, {"field": "isBlastingFurnaceGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isSmokerFilteringCraftable", "shape": {"type": "BYTE"}}]}}, {"field": "DeathTime", "shape": {"type": "SHORT"}}, {"field": "XpSeed", "shape": {"type": "INT"}}, {"field": "XpTotal", "shape": {"type": "INT"}}, {"field": "UUID", "shape": {"type": "INT_ARRAY"}}, {"field": "playerGameType", "shape": {"type": "INT"}}, {"field": "seenCredits", "shape": {"type": "BYTE"}}, {"field": "Motion", "shape": {"type": "LIST", "element": "DOUBLE", "count": 3, "first_item_shape": {"type": "DOUBLE"}}}, {"field": "Health", "shape": {"type": "FLOAT"}}, {"field": "foodSaturationLevel", "shape": {"type": "FLOAT"}}, {"field": "ignore_fall_damage_from_current_explosion", "shape": {"type": "BYTE"}}, {"field": "Air", "shape": {"type": "SHORT"}}, {"field": "OnGround", "shape": {"type": "BYTE"}}, {"field": "Dimension", "shape": {"type": "STRING"}}, {"field": "Rotation", "shape": {"type": "LIST", "element": "FLOAT", "count": 2, "first_item_shape": {"type": "FLOAT"}}}, {"field": "XpLevel", "shape": {"type": "INT"}}, {"field": "current_impulse_context_reset_grace_time", "shape": {"type": "INT"}}, {"field": "warden_spawn_tracker", "shape": {"type": "COMPOUND", "fields": [{"field": "warning_level", "shape": {"type": "INT"}}, {"field": "ticks_since_last_warning", "shape": {"type": "INT"}}, {"field": "cooldown_ticks", "shape": {"type": "INT"}}]}}, {"field": "Score", "shape": {"type": "INT"}}, {"field": "Pos", "shape": {"type": "LIST", "element": "DOUBLE", "count": 3, "first_item_shape": {"type": "DOUBLE"}}}, {"field": "Fire", "shape": {"type": "SHORT"}}, {"field": "XpP", "shape": {"type": "FLOAT"}}, {"field": "EnderItems", "shape": {"type": "LIST", "element": "END", "count": 0, "first_item_shape": null}}, {"field": "attributes", "shape": {"type": "LIST", "element": "COMPOUND", "count": 4, "first_item_shape": {"type": "COMPOUND", "fields": [{"field": "id", "shape": {"type": "STRING"}}, {"field": "base", "shape": {"type": "DOUBLE"}}]}}}, {"field": "DataVersion", "shape": {"type": "INT"}}, {"field": "foodLevel", "shape": {"type": "INT"}}, {"field": "foodExhaustionLevel", "shape": {"type": "FLOAT"}}, {"field": "spawn_extra_particles_on_fall", "shape": {"type": "BYTE"}}, {"field": "HurtTime", "shape": {"type": "SHORT"}}, {"field": "SelectedItemSlot", "shape": {"type": "INT"}}, {"field": "Inventory", "shape": {"type": "LIST", "element": "END", "count": 0, "first_item_shape": null}}, {"field": "foodTickTimer", "shape": {"type": "INT"}}]}

--- playerdata/ea04c93a-d122-4b7b-baee-1c53d5ae535e.dat ---
compression= GZIP root_name= '' uncompressed_bytes= 1579
{"type": "COMPOUND", "fields": [{"field": "Brain", "shape": {"type": "COMPOUND", "fields": [{"field": "memories", "shape": {"type": "COMPOUND", "fields": []}}]}}, {"field": "HurtByTimestamp", "shape": {"type": "INT"}}, {"field": "SleepTimer", "shape": {"type": "SHORT"}}, {"field": "Invulnerable", "shape": {"type": "BYTE"}}, {"field": "FallFlying", "shape": {"type": "BYTE"}}, {"field": "PortalCooldown", "shape": {"type": "INT"}}, {"field": "AbsorptionAmount", "shape": {"type": "FLOAT"}}, {"field": "abilities", "shape": {"type": "COMPOUND", "fields": [{"field": "invulnerable", "shape": {"type": "BYTE"}}, {"field": "mayfly", "shape": {"type": "BYTE"}}, {"field": "instabuild", "shape": {"type": "BYTE"}}, {"field": "walkSpeed", "shape": {"type": "FLOAT"}}, {"field": "mayBuild", "shape": {"type": "BYTE"}}, {"field": "flying", "shape": {"type": "BYTE"}}, {"field": "flySpeed", "shape": {"type": "FLOAT"}}]}}, {"field": "FallDistance", "shape": {"type": "FLOAT"}}, {"field": "recipeBook", "shape": {"type": "COMPOUND", "fields": [{"field": "recipes", "shape": {"type": "LIST", "element": "STRING", "count": 1, "first_item_shape": {"type": "STRING"}}}, {"field": "isBlastingFurnaceFilteringCraftable", "shape": {"type": "BYTE"}}, {"field": "isSmokerGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isFilteringCraftable", "shape": {"type": "BYTE"}}, {"field": "toBeDisplayed", "shape": {"type": "LIST", "element": "STRING", "count": 1, "first_item_shape": {"type": "STRING"}}}, {"field": "isFurnaceGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isFurnaceFilteringCraftable", "shape": {"type": "BYTE"}}, {"field": "isBlastingFurnaceGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isSmokerFilteringCraftable", "shape": {"type": "BYTE"}}]}}, {"field": "DeathTime", "shape": {"type": "SHORT"}}, {"field": "XpSeed", "shape": {"type": "INT"}}, {"field": "XpTotal", "shape": {"type": "INT"}}, {"field": "UUID", "shape": {"type": "INT_ARRAY"}}, {"field": "playerGameType", "shape": {"type": "INT"}}, {"field": "seenCredits", "shape": {"type": "BYTE"}}, {"field": "Motion", "shape": {"type": "LIST", "element": "DOUBLE", "count": 3, "first_item_shape": {"type": "DOUBLE"}}}, {"field": "Health", "shape": {"type": "FLOAT"}}, {"field": "foodSaturationLevel", "shape": {"type": "FLOAT"}}, {"field": "ignore_fall_damage_from_current_explosion", "shape": {"type": "BYTE"}}, {"field": "Air", "shape": {"type": "SHORT"}}, {"field": "OnGround", "shape": {"type": "BYTE"}}, {"field": "Dimension", "shape": {"type": "STRING"}}, {"field": "Rotation", "shape": {"type": "LIST", "element": "FLOAT", "count": 2, "first_item_shape": {"type": "FLOAT"}}}, {"field": "XpLevel", "shape": {"type": "INT"}}, {"field": "current_impulse_context_reset_grace_time", "shape": {"type": "INT"}}, {"field": "warden_spawn_tracker", "shape": {"type": "COMPOUND", "fields": [{"field": "warning_level", "shape": {"type": "INT"}}, {"field": "ticks_since_last_warning", "shape": {"type": "INT"}}, {"field": "cooldown_ticks", "shape": {"type": "INT"}}]}}, {"field": "Score", "shape": {"type": "INT"}}, {"field": "Pos", "shape": {"type": "LIST", "element": "DOUBLE", "count": 3, "first_item_shape": {"type": "DOUBLE"}}}, {"field": "Fire", "shape": {"type": "SHORT"}}, {"field": "XpP", "shape": {"type": "FLOAT"}}, {"field": "EnderItems", "shape": {"type": "LIST", "element": "END", "count": 0, "first_item_shape": null}}, {"field": "attributes", "shape": {"type": "LIST", "element": "COMPOUND", "count": 4, "first_item_shape": {"type": "COMPOUND", "fields": [{"field": "id", "shape": {"type": "STRING"}}, {"field": "base", "shape": {"type": "DOUBLE"}}]}}}, {"field": "DataVersion", "shape": {"type": "INT"}}, {"field": "foodLevel", "shape": {"type": "INT"}}, {"field": "foodExhaustionLevel", "shape": {"type": "FLOAT"}}, {"field": "spawn_extra_particles_on_fall", "shape": {"type": "BYTE"}}, {"field": "HurtTime", "shape": {"type": "SHORT"}}, {"field": "SelectedItemSlot", "shape": {"type": "INT"}}, {"field": "Inventory", "shape": {"type": "LIST", "element": "COMPOUND", "count": 1, "first_item_shape": {"type": "COMPOUND", "fields": [{"field": "count", "shape": {"type": "INT"}}, {"field": "Slot", "shape": {"type": "BYTE"}}, {"field": "id", "shape": {"type": "STRING"}}]}}}, {"field": "foodTickTimer", "shape": {"type": "INT"}}]}

--- playerdata/292580fb-4402-4262-b7d4-8151cdf8e48c.dat_old ---
compression= GZIP root_name= '' uncompressed_bytes= 1530
{"type": "COMPOUND", "fields": [{"field": "Brain", "shape": {"type": "COMPOUND", "fields": [{"field": "memories", "shape": {"type": "COMPOUND", "fields": []}}]}}, {"field": "HurtByTimestamp", "shape": {"type": "INT"}}, {"field": "SleepTimer", "shape": {"type": "SHORT"}}, {"field": "Invulnerable", "shape": {"type": "BYTE"}}, {"field": "FallFlying", "shape": {"type": "BYTE"}}, {"field": "PortalCooldown", "shape": {"type": "INT"}}, {"field": "AbsorptionAmount", "shape": {"type": "FLOAT"}}, {"field": "abilities", "shape": {"type": "COMPOUND", "fields": [{"field": "invulnerable", "shape": {"type": "BYTE"}}, {"field": "mayfly", "shape": {"type": "BYTE"}}, {"field": "instabuild", "shape": {"type": "BYTE"}}, {"field": "walkSpeed", "shape": {"type": "FLOAT"}}, {"field": "mayBuild", "shape": {"type": "BYTE"}}, {"field": "flying", "shape": {"type": "BYTE"}}, {"field": "flySpeed", "shape": {"type": "FLOAT"}}]}}, {"field": "FallDistance", "shape": {"type": "FLOAT"}}, {"field": "recipeBook", "shape": {"type": "COMPOUND", "fields": [{"field": "recipes", "shape": {"type": "LIST", "element": "STRING", "count": 1, "first_item_shape": {"type": "STRING"}}}, {"field": "isBlastingFurnaceFilteringCraftable", "shape": {"type": "BYTE"}}, {"field": "isSmokerGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isFilteringCraftable", "shape": {"type": "BYTE"}}, {"field": "toBeDisplayed", "shape": {"type": "LIST", "element": "STRING", "count": 1, "first_item_shape": {"type": "STRING"}}}, {"field": "isFurnaceGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isFurnaceFilteringCraftable", "shape": {"type": "BYTE"}}, {"field": "isBlastingFurnaceGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isSmokerFilteringCraftable", "shape": {"type": "BYTE"}}]}}, {"field": "DeathTime", "shape": {"type": "SHORT"}}, {"field": "XpSeed", "shape": {"type": "INT"}}, {"field": "XpTotal", "shape": {"type": "INT"}}, {"field": "UUID", "shape": {"type": "INT_ARRAY"}}, {"field": "playerGameType", "shape": {"type": "INT"}}, {"field": "seenCredits", "shape": {"type": "BYTE"}}, {"field": "Motion", "shape": {"type": "LIST", "element": "DOUBLE", "count": 3, "first_item_shape": {"type": "DOUBLE"}}}, {"field": "Health", "shape": {"type": "FLOAT"}}, {"field": "foodSaturationLevel", "shape": {"type": "FLOAT"}}, {"field": "ignore_fall_damage_from_current_explosion", "shape": {"type": "BYTE"}}, {"field": "Air", "shape": {"type": "SHORT"}}, {"field": "OnGround", "shape": {"type": "BYTE"}}, {"field": "Dimension", "shape": {"type": "STRING"}}, {"field": "Rotation", "shape": {"type": "LIST", "element": "FLOAT", "count": 2, "first_item_shape": {"type": "FLOAT"}}}, {"field": "XpLevel", "shape": {"type": "INT"}}, {"field": "current_impulse_context_reset_grace_time", "shape": {"type": "INT"}}, {"field": "warden_spawn_tracker", "shape": {"type": "COMPOUND", "fields": [{"field": "warning_level", "shape": {"type": "INT"}}, {"field": "ticks_since_last_warning", "shape": {"type": "INT"}}, {"field": "cooldown_ticks", "shape": {"type": "INT"}}]}}, {"field": "Score", "shape": {"type": "INT"}}, {"field": "Pos", "shape": {"type": "LIST", "element": "DOUBLE", "count": 3, "first_item_shape": {"type": "DOUBLE"}}}, {"field": "Fire", "shape": {"type": "SHORT"}}, {"field": "XpP", "shape": {"type": "FLOAT"}}, {"field": "EnderItems", "shape": {"type": "LIST", "element": "END", "count": 0, "first_item_shape": null}}, {"field": "attributes", "shape": {"type": "LIST", "element": "COMPOUND", "count": 4, "first_item_shape": {"type": "COMPOUND", "fields": [{"field": "id", "shape": {"type": "STRING"}}, {"field": "base", "shape": {"type": "DOUBLE"}}]}}}, {"field": "DataVersion", "shape": {"type": "INT"}}, {"field": "foodLevel", "shape": {"type": "INT"}}, {"field": "foodExhaustionLevel", "shape": {"type": "FLOAT"}}, {"field": "spawn_extra_particles_on_fall", "shape": {"type": "BYTE"}}, {"field": "HurtTime", "shape": {"type": "SHORT"}}, {"field": "SelectedItemSlot", "shape": {"type": "INT"}}, {"field": "Inventory", "shape": {"type": "LIST", "element": "END", "count": 0, "first_item_shape": null}}, {"field": "foodTickTimer", "shape": {"type": "INT"}}]}

--- playerdata/ea04c93a-d122-4b7b-baee-1c53d5ae535e.dat_old ---
compression= GZIP root_name= '' uncompressed_bytes= 1579
{"type": "COMPOUND", "fields": [{"field": "Brain", "shape": {"type": "COMPOUND", "fields": [{"field": "memories", "shape": {"type": "COMPOUND", "fields": []}}]}}, {"field": "HurtByTimestamp", "shape": {"type": "INT"}}, {"field": "SleepTimer", "shape": {"type": "SHORT"}}, {"field": "Invulnerable", "shape": {"type": "BYTE"}}, {"field": "FallFlying", "shape": {"type": "BYTE"}}, {"field": "PortalCooldown", "shape": {"type": "INT"}}, {"field": "AbsorptionAmount", "shape": {"type": "FLOAT"}}, {"field": "abilities", "shape": {"type": "COMPOUND", "fields": [{"field": "invulnerable", "shape": {"type": "BYTE"}}, {"field": "mayfly", "shape": {"type": "BYTE"}}, {"field": "instabuild", "shape": {"type": "BYTE"}}, {"field": "walkSpeed", "shape": {"type": "FLOAT"}}, {"field": "mayBuild", "shape": {"type": "BYTE"}}, {"field": "flying", "shape": {"type": "BYTE"}}, {"field": "flySpeed", "shape": {"type": "FLOAT"}}]}}, {"field": "FallDistance", "shape": {"type": "FLOAT"}}, {"field": "recipeBook", "shape": {"type": "COMPOUND", "fields": [{"field": "recipes", "shape": {"type": "LIST", "element": "STRING", "count": 1, "first_item_shape": {"type": "STRING"}}}, {"field": "isBlastingFurnaceFilteringCraftable", "shape": {"type": "BYTE"}}, {"field": "isSmokerGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isFilteringCraftable", "shape": {"type": "BYTE"}}, {"field": "toBeDisplayed", "shape": {"type": "LIST", "element": "STRING", "count": 1, "first_item_shape": {"type": "STRING"}}}, {"field": "isFurnaceGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isFurnaceFilteringCraftable", "shape": {"type": "BYTE"}}, {"field": "isBlastingFurnaceGuiOpen", "shape": {"type": "BYTE"}}, {"field": "isSmokerFilteringCraftable", "shape": {"type": "BYTE"}}]}}, {"field": "DeathTime", "shape": {"type": "SHORT"}}, {"field": "XpSeed", "shape": {"type": "INT"}}, {"field": "XpTotal", "shape": {"type": "INT"}}, {"field": "UUID", "shape": {"type": "INT_ARRAY"}}, {"field": "playerGameType", "shape": {"type": "INT"}}, {"field": "seenCredits", "shape": {"type": "BYTE"}}, {"field": "Motion", "shape": {"type": "LIST", "element": "DOUBLE", "count": 3, "first_item_shape": {"type": "DOUBLE"}}}, {"field": "Health", "shape": {"type": "FLOAT"}}, {"field": "foodSaturationLevel", "shape": {"type": "FLOAT"}}, {"field": "ignore_fall_damage_from_current_explosion", "shape": {"type": "BYTE"}}, {"field": "Air", "shape": {"type": "SHORT"}}, {"field": "OnGround", "shape": {"type": "BYTE"}}, {"field": "Dimension", "shape": {"type": "STRING"}}, {"field": "Rotation", "shape": {"type": "LIST", "element": "FLOAT", "count": 2, "first_item_shape": {"type": "FLOAT"}}}, {"field": "XpLevel", "shape": {"type": "INT"}}, {"field": "current_impulse_context_reset_grace_time", "shape": {"type": "INT"}}, {"field": "warden_spawn_tracker", "shape": {"type": "COMPOUND", "fields": [{"field": "warning_level", "shape": {"type": "INT"}}, {"field": "ticks_since_last_warning", "shape": {"type": "INT"}}, {"field": "cooldown_ticks", "shape": {"type": "INT"}}]}}, {"field": "Score", "shape": {"type": "INT"}}, {"field": "Pos", "shape": {"type": "LIST", "element": "DOUBLE", "count": 3, "first_item_shape": {"type": "DOUBLE"}}}, {"field": "Fire", "shape": {"type": "SHORT"}}, {"field": "XpP", "shape": {"type": "FLOAT"}}, {"field": "EnderItems", "shape": {"type": "LIST", "element": "END", "count": 0, "first_item_shape": null}}, {"field": "attributes", "shape": {"type": "LIST", "element": "COMPOUND", "count": 4, "first_item_shape": {"type": "COMPOUND", "fields": [{"field": "id", "shape": {"type": "STRING"}}, {"field": "base", "shape": {"type": "DOUBLE"}}]}}}, {"field": "DataVersion", "shape": {"type": "INT"}}, {"field": "foodLevel", "shape": {"type": "INT"}}, {"field": "foodExhaustionLevel", "shape": {"type": "FLOAT"}}, {"field": "spawn_extra_particles_on_fall", "shape": {"type": "BYTE"}}, {"field": "HurtTime", "shape": {"type": "SHORT"}}, {"field": "SelectedItemSlot", "shape": {"type": "INT"}}, {"field": "Inventory", "shape": {"type": "LIST", "element": "COMPOUND", "count": 1, "first_item_shape": {"type": "COMPOUND", "fields": [{"field": "count", "shape": {"type": "INT"}}, {"field": "Slot", "shape": {"type": "BYTE"}}, {"field": "id", "shape": {"type": "STRING"}}]}}}, {"field": "foodTickTimer", "shape": {"type": "INT"}}]}

--- advancements/292580fb-4402-4262-b7d4-8151cdf8e48c.json ---
{"root": "OBJECT", "keys": ["DataVersion", "minecraft:adventure/adventuring_time", "minecraft:recipes/decorations/crafting_table"]}

--- advancements/ea04c93a-d122-4b7b-baee-1c53d5ae535e.json ---
{"root": "OBJECT", "keys": ["DataVersion", "minecraft:adventure/adventuring_time", "minecraft:recipes/decorations/crafting_table"]}

--- stats/292580fb-4402-4262-b7d4-8151cdf8e48c.json ---
{"root": "OBJECT", "keys": ["DataVersion", "stats"]}

--- stats/ea04c93a-d122-4b7b-baee-1c53d5ae535e.json ---
{"root": "OBJECT", "keys": ["DataVersion", "stats"]}

===== 검사 종료: 원본 파일 변경 없음 =====
