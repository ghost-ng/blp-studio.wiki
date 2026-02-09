# Technical Specs

Deep-dive reference for the internal structures and binary formats behind Civilization VII's asset packaging system.

---

## BLP File Layout

A `.blp` file has three major regions:

```
+-----------------------------+  0x0000
| File Header (1024 bytes)    |  Magic "CIVBLP", offsets, file size
+-----------------------------+  0x0400 (packageDataOffset)
| Package Data                |  Preamble + Header + 5 Stripes
|   - RootTypeName            |    "BLP::Package\0"
|   - TypeInfoStripe          |    Embedded reflection metadata
|   - PackageBlock            |    Serialized object graph
|   - TempData                |    Allocation table + strings
|   - ResourceLinker           |    (empty in all observed files)
+-----------------------------+  bigDataOffset
| Embedded BigData (optional) |  Raw asset payloads
+-----------------------------+  EOF
```

All multi-byte fields are **little-endian**.

---

## File Header (1024 bytes)

```
Offset  Size  Type    Field                 Description
------  ----  ------  --------------------  -----------
0x00    6     char[]  magic                 "CIVBLP" (ASCII)
0x06    2     u16     version               Always 1
0x08    4     u32     packageDataOffset     Always 0x400
0x0C    4     u32     packageDataSize       fileSize - 0x400
0x10    4     u32     bigDataOffset         Start of embedded BigData (0 if none)
0x14    4     u32     bigDataCount          Number of BigData entries
0x18    4     u32     fileSize              Total file size
0x1C    24    u8[]    reserved              Zeros
0x34    4     u32     packageDataOffset_dup Duplicate of offset 0x08
0x38    16    u8[]    hash                  16-byte file hash / GUID
0x48    952   u8[]    padding               Zeros to fill 1024 bytes
```

---

## Package Preamble (16 bytes)

Begins at `packageDataOffset` (0x400):

```
Offset  Size  Type  Field        Value (all observed files)
------  ----  ----  ----------   -------------------------
0x00    4     u32   version      5
0x04    2     u16   ptr_size     8 (64-bit pointers)
0x06    2     u16   alignment    8
0x08    4     u32   header_size  72 (0x48)
0x0C    4     u32   endian       1
```

---

## Package Header (72 bytes)

Defines five **stripes** (contiguous data segments), each with an offset (relative to `packageDataOffset`) and size:

```
Header Offset  Stripe             Purpose
-------------  -----------------  -------
0x00           ResourceLinker     External resource links (empty, size=0)
0x08           PackageBlock       Serialized object data
0x10           TempData           Strings + allocation table
0x18           TypeInfoStripe     Type system reflection data
0x20           RootTypeName       Root type string ("BLP::Package\0")
```

Trailing fields:

```
0x28  u32  linkerDataOffset         Allocation table offset within TempData
0x2C  u32  reserved[3]              Zeros
0x38  u32  packageBlockAlignment    16 (0x10)
0x3C  u32  sizeOfTypeInfoEntry      32 (0x20)
0x40  u32  sizeOfPackageAllocation  40 (0x28)
0x44  u32  reserved                 16 (0x10)
```

Stripes are laid out contiguously in order: RootTypeName, TypeInfoStripe, PackageBlock, TempData.

---

## Allocation Table

Located at `packageDataOffset + TempData.offset + linkerDataOffset`. Each entry is 40 bytes:

```
Offset  Size  Type  Field          Description
------  ----  ----  ------------   -----------
0x00    8     u64   stripeIndex    Low byte = target stripe (0=PackageBlock, 1=TempData)
0x08    4     u32   byteOffset     Offset within target stripe
0x0C    4     u32   allocSize      Total allocation size in bytes
0x10    4     u32   elementCount   Number of array elements (1 for single objects)
0x14    4     u32   padding        Always 0
0x18    8     u64   userData       Parent/self type pointer (ptr64)
0x20    8     u64   typeNamePtr    ptr64 to type name string allocation
```

**Entry count** = `(TempData.size - linkerDataOffset) / 40`

### Pointer Resolution (ptr64)

Every 64-bit pointer field in serialized data follows this rule:
- **Value 0** = null pointer
- **Value N > 0** = allocation entry at index `N - 1`

This 1-based indexing allows the engine to distinguish null from the first allocation.

---

## Type System (TypeInfoStripe)

The TypeInfoStripe is itself a **nested serialized package** with an identical structure: Preamble (16 bytes) + Header (72 bytes) + 5 stripes. Its root type name is `"TypeInfoStripe"`.

### TypeVersion (48 bytes)

Describes a single type (struct, pointer, fundamental, enum):

```
Offset  Size  Type  Field                   Description
------  ----  ----  ----------------------  -----------
0x00    8     u64   m_sTypeName             ptr64 -> type name string
0x08    8     u64   m_sUnderlyingTypeName   ptr64 -> underlying type (0=none)
0x10    8     u64   m_Fields                ptr64 -> FieldVersion array
0x18    4     u32   m_nFieldCount           Number of fields
0x1C    4     u32   m_nFieldCount_dup       Duplicate
0x20    4     u32   m_uiVersion             Always 1
0x24    4     u32   m_uiSize                sizeof(type) in bytes
0x28    4     u32   m_uiTypeTraitFlags      Bitflags (see below)
0x2C    4     u32   padding                 Always 0
```

**Type Trait Flags:**

| Flag | Value | Meaning |
|------|-------|---------|
| ARRAY | 0x01 | Array/vector type, has underlying element type |
| POINTER | 0x02 | Pointer type (T*) |
| FUNDAMENTAL | 0x04 | Primitive type (int32, float, bool, char, etc.) |
| POLYMORPHIC | 0x10 | Has vtable; first 8 bytes of instance are vtable ptr |

Polymorphic types (e.g., `BLP::Package`, `BLP::TextureEntry`) have real fields starting at offset +8 past the vtable pointer.

### FieldVersion (24 bytes)

Describes a single field within a struct:

```
Offset  Size  Type  Field          Description
------  ----  ----  -------------- -----------
0x00    8     u64   m_sFieldName   ptr64 -> field name string
0x08    8     u64   m_sTypeName    ptr64 -> field type name string
0x10    4     u32   m_uiVersion    Always 1
0x14    4     u32   m_uiAddress    Byte offset of field in parent struct
```

### EnumVersion (24 bytes)

Describes an enumeration type:

```
Offset  Size  Type  Field         Description
------  ----  ----  ------------- -----------
0x00    8     u64   m_sTypeName   ptr64 -> enum name
0x08    8     u64   m_Constants   ptr64 -> EnumConstant array
0x10    4     u32   m_uiVersion   Version
0x14    4     u32   padding       0
```

### EnumConstant (16 bytes)

```
Offset  Size  Type  Field    Description
------  ----  ----  ------   -----------
0x00    8     u64   sName    ptr64 -> constant name string
0x08    4     i32   iValue   Integer value
0x0C    4     u32   padding  0
```

### Fundamental Types

| Type | Size | Description |
|------|------|-------------|
| `int32` | 4 | Signed 32-bit integer |
| `uint8` | 1 | Unsigned 8-bit |
| `uint16` | 2 | Unsigned 16-bit |
| `uint32` | 4 | Unsigned 32-bit |
| `uint64` | 8 | Unsigned 64-bit |
| `float` | 4 | IEEE 754 single precision |
| `bool` | 1 | Boolean (0 or 1) |
| `char` | 1 | ASCII character |

### Container Types

| Pattern | Size | Description |
|---------|------|-------------|
| `BLP::BLPPtr<T>` | 8 | Smart pointer (wraps `Ptr64Support::Storage<T>`) |
| `BLP::BLPVector<T>` | 16 | Vector: 8-byte ptr64 + u32 count + u32 capacity |
| `ptr64<T>` | 8 | Raw 64-bit pointer |
| `String::BasicT<...>` | 8 | String ptr64 to char alloc with 8-byte inline header |

**Vector layout** (`LinearAlloc::LinearBlock<T>`, 16 bytes):
- `+0` ptr64 to array allocation
- `+8` u32 element count
- `+12` u32 current capacity

---

## Entry Types

### BLP::TextureEntry (88 bytes, polymorphic)

```
Offset  Field                  Type      Description
------  ---------------------  --------  -----------
+ 8     m_Name                 String    Texture name (matches CIVBIG filename)
+16     m_pStorage             ptr64     Runtime pointer (null in file)
+24     m_pAllocator           ptr64     Runtime pointer (null in file)
+32     m_nOffset              u64       Offset into BigData or CIVBIG (0x10 for external)
+40     m_nSize                u32       Compressed data size
+44     m_mFlags               u32       Flags
+48     m_nNameHash            u32       FNV-like hash of name
+56     m_hGraphicsHandle      u64       Runtime handle (0 in file)
+64     m_TextureClass         String    "Model_BaseColor", "Model_Normal", etc.
+72     m_eFormat              u16       DXGI_FORMAT enum value
+74     m_nPackedSwizzleMask   u16       Channel swizzle mask
+76     m_nWidth               u16       Width in pixels
+78     m_nHeight              u16       Height in pixels
+80     m_nDepth               u16       Depth (1 for 2D)
+82     m_nArraySize           u16       Array size (1 for single texture)
+84     m_nMips                u8        Mipmap level count (CRITICAL for raw size calc)
+85     m_eType                u8        Texture type (0 = 2D)
+86     m_nDroppedMips         u8        Mips dropped for LOD
```

### BLP::BlobEntry (polymorphic)

```
Offset  Field          Type      Description
------  -------------- --------  -----------
+ 8     m_Name         String    Blob name (matches CIVBIG filename)
        m_nBlobType    u32       Blob type ID (see table)
        m_nOffset      u64       Data offset
        m_nSize        u32       Data size in bytes
        m_mFlags       u32       2=external, 66=external+audio, 128=embedded
        m_nNameHash    u32       FNV-like hash
```

**Blob Type IDs:**

| ID | Type | Extension | Magic | Description |
|----|------|-----------|-------|-------------|
| 0 | Heightmap | .hmu | `hmu0` | Terrain heightmap data |
| 1 | Blend HM | .bmu | `bmu0` | Terrain blend heightmap |
| 2 | ID Map | .idm | `IDM0` | Terrain ID map |
| 5 | Animation | .anim | `0xB06AB06A` | Animation clip data |
| 6 | StateSet | .ssid | `SSID` | State set (embedded BigData only) |
| 7 | Audio | .wav | `RIFF` | Wwise Vorbis audio (RIFF/WAVE) |
| 9 | Blend Mesh | .bmu | `bmu0` | Blend mesh data |
| 11 | Mesh | .bin | varies | Coast/river mesh vertices |
| 12 | Skeleton | .skel | `RootNode` | Bone hierarchy data |
| 13 | Collision | .bin | varies | Collision mesh data |

### BLP::GpuBufferEntry (polymorphic)

```
Offset  Field                Type      Description
------  -------------------  --------  -----------
+ 8     m_Name               String    Buffer name (prefix "GB_")
        m_MaterialName       String    Associated material (often empty)
        m_nBytesPerElement   u32       Bytes per element (usually 1)
        m_nElementCount      u32       Number of elements
        m_nOffset            u64       Data offset
        m_nSize              u32       Data size in bytes
        m_mFlags             u32       Flags (134 = typical)
        m_nNameHash          u32       Name hash
        m_nMaterialHash      u32       Material hash (0 if none)
```

### BLP::SoundBankEntry (polymorphic)

```
Offset  Field                         Type      Description
------  ----------------------------  --------  -----------
+ 8     m_Name                        String    Sound bank name (prefix "SOUNDBANK_")
        m_nOffset                     u64       Data offset
        m_nSize                       u32       Data size in bytes
        m_mFlags                      u32       Flags (2 = typical)
        m_nNameHash                   u32       Name hash
        m_nNonLocalizedBankNameHash   u32       Hash for non-localized variant
        m_nSBFlags                    u32       Sound bank flags (0 = typical)
```

Sound banks are **Wwise BNK** files (magic `BKHD`, bank version 145 = Wwise 2022+).

---

## CIVBIG Container Format

External asset payloads are stored as individual CIVBIG files in `SHARED_DATA` directories. Each file wraps a single asset.

### Header (16 bytes)

```
Offset  Size  Type    Field        Description
------  ----  ------  ----------   -----------
0x00    6     char[]  magic        "CIVBIG" (ASCII)
0x06    2     u8[]    padding      0x00
0x08    4     u32     payloadSize  Size of payload data
0x0C    2     u16     dataOffset   Offset to payload (always 0x10)
0x0E    2     u16     typeFlag     Asset type identifier
0x10    ...   u8[]    payload      Compressed or raw data
```

Files are padded to **512-byte alignment**.

### Type Flags

| Flag | Content | Filename Prefix |
|------|---------|-----------------|
| 0 | GPU buffer (vertex/index data) | `GB_` |
| 1 | Texture (BCn compressed pixels) | `TEXTURE_` |
| 2 | Blob (animation, audio, skeleton, etc.) | `BLOB_` |
| 3 | Sound bank (Wwise BNK) | `SOUNDBANK_` |

---

## Oodle Compression

Most asset payloads are compressed with **Oodle Kraken** (RAD Game Tools / Epic Games).

### Identification

- First byte of compressed data: `0x8C`
- Second byte: typically `0x06`
- Small assets (< ~50 bytes) may be stored uncompressed

### Decompression API

```c
int64_t OodleLZ_Decompress(
    const void* compBuf,       // Compressed input
    int64_t     compLen,       // Compressed length
    void*       rawBuf,        // Output buffer
    int64_t     rawLen,        // MUST be exact expected size
    int         fuzzSafe,      // 1
    int         checkCRC,      // 0
    int         verbosity,     // 0
    void*       decBufBase,    // NULL
    int64_t     decBufSize,    // 0
    void*       fpCallback,    // NULL
    void*       callbackUserData, // NULL
    void*       decoderMemory, // NULL
    int64_t     decoderMemorySize, // 0
    int         threadPhase    // 0
);
```

**Critical:** `rawLen` must be the exact uncompressed size. Wrong size = decompression failure (returns 0). For textures, compute from dimensions, format, and mip count.

### DLL Source

The game statically links Oodle (no standalone DLL shipped). The `oo2core_9_win64.dll` needed by BLP Studio must be obtained from your Civilization VII installation or another game that ships the DLL.

---

## DXGI Texture Formats

Formats observed across Civilization VII textures:

| ID | DXGI_FORMAT | Block Size | Typical Usage |
|----|-------------|------------|---------------|
| 10 | R16G16B16A16_FLOAT | 8 bpp | HDR textures |
| 28 | R8G8B8A8_UNORM | 4 bpp | Uncompressed color |
| 29 | R8G8B8A8_UNORM_SRGB | 4 bpp | Uncompressed sRGB |
| 34 | R16G16_FLOAT | 4 bpp | 2-channel float |
| 71 | BC1_UNORM | 8 bytes per 4x4 | Low-quality color, ORM maps |
| 72 | BC1_UNORM_SRGB | 8 bytes per 4x4 | Base color textures |
| 77 | BC3_UNORM_SRGB | 16 bytes per 4x4 | Color + alpha |
| 80 | BC4_UNORM | 8 bytes per 4x4 | Single-channel (AO, translucency) |
| 83 | BC5_UNORM | 16 bytes per 4x4 | Normal maps, tint maps |
| 95 | BC6H_UF16 | 16 bytes per 4x4 | HDR textures |
| 98 | BC7_UNORM | 16 bytes per 4x4 | High-quality UI textures |
| 99 | BC7_UNORM_SRGB | 16 bytes per 4x4 | High-quality sRGB |

### Raw Size Calculation

For **BCn block-compressed** formats (4x4 block size):

```python
total = 0
for m in range(mip_count):
    mw = max(1, width >> m)
    mh = max(1, height >> m)
    blocks_w = max(1, (mw + 3) // 4)
    blocks_h = max(1, (mh + 3) // 4)
    total += blocks_w * blocks_h * block_size
```

For **uncompressed** formats:

```python
total = sum(max(1, w >> m) * max(1, h >> m) * bpp for m in range(mip_count))
```

### DDS Output

BLP Studio writes textures as DDS with the DX10 extended header:
- Standard DDS header: 128 bytes (magic `DDS `, `DDPF_FOURCC` = `DX10`)
- DX10 extension: 20 bytes (actual `DXGI_FORMAT`, resource dimension, array size)
- **Total header: 148 bytes** before pixel data

---

## BLP Loading Architecture

How the game engine loads and resolves BLP assets at runtime.

### URI Schemes

The game UI (Coherent GameFace / cohtml) uses two custom URI schemes:

| Scheme | Maps To | Example |
|--------|---------|---------|
| `fs://game/` | Filesystem files relative to module dirs | `fs://game/core/ui/shell/root-shell.html` |
| `blp:` | Texture assets inside loaded BLP packages | `blp:base_tooltip-bg` |

### `blp:` Resource Flow

1. CSS/JS references `url("blp:base_tooltip-bg")`
2. cohtml issues a GET request through its resource handler
3. Native C++ intercepts: `"Checking BLP for entry: base_tooltip-bg"`
4. Engine searches all loaded BLP packages for matching `m_Name`
5. Texture is decoded and returned to cohtml for rendering

### Package Loading Pipeline

```
modinfo.xml               .dep file                   BLP files
  <UpdateArt>        -->    <LibraryDependencies>  -->   Material.blp
    <Item>Civ7</Item>         Material, StandardAsset      Material.2.blp
                              VFX, Script, UI              ...
```

**Load stages:**
1. `UpdateGameArt()` — Entry point
2. `QueueRequests()` — Queue BLP files with ordinals
3. `LoadPackages()` — Read and parse BLP files
4. `ProcessLibraries()` — Resolve cross-references

### Ordinal Priority System

BLP packages load with ordinal values that determine override priority:

| Ordinal | Source | Notes |
|---------|--------|-------|
| 0 | boot-shell | Highest priority, loaded first |
| 100 | _High quality variants | Quality-level overrides |
| 200+ | DLC packages | Increments of 200 per DLC |

Later-loaded packages can **override** assets from earlier ones when they share the same `m_Name`.

### Override Directories

The engine checks three locations (in priority order):

1. `AppData/.../Overrides/Branch/<path>/Platforms/Windows/BLPs/`
2. `AppData/.../Overrides/Local/<path>/Platforms/Windows/BLPs/`
3. `<GameRoot>/<path>/Platforms/Windows/BLPs/`

### Hash Validation

BLP files must match a "library hash" recorded in the `.dep` file. Mismatched files are rejected:
```
BLP "...\Material_Low.12.blp" not loading since it was not found in the package info.
```

---

## SHARED_DATA Statistics

The base game's SHARED_DATA directory contains **41,569** CIVBIG files:

| Asset Type | Count | Percentage |
|------------|-------|------------|
| Textures (TEXTURE_) | 18,186 | 43.7% |
| GPU Buffers (GB_) | 13,112 | 31.5% |
| Blobs (BLOB_) | 8,099 | 19.5% |
| Sound Banks (SOUNDBANK_) | 2,172 | 5.2% |

### BLP File Families

| Family | File Count | BigData Mode | Primary Contents |
|--------|------------|--------------|------------------|
| Material | 16 | External | PBR textures (18,168 unique) |
| Material_Low | 16 | External | Low-res texture variants |
| StandardAsset | 8 | Embedded | Blobs (2,619), GPU (1,254), Sounds (780) |
| StandardAsset_High | 8 | Embedded | High-quality mesh/buffer variants |
| StandardAsset_Low | 8 | Embedded | Low-quality mesh/buffer variants |
| Script | 1 | Embedded | 13 blobs + 71 sound banks |
| UI | 1 | External | UI textures |
| UISlugs | 1 | External | UI icon textures |
| VFX | 1 | External | Visual effects data |
| VFX_High | 1 | External | High-quality VFX |
| VFX_Low | 1 | External | Low-quality VFX |

---

## Known Enums

### BLP::ValueType

```
FLOAT      = 0     COORD2D    = 6
INT        = 1     COORD3D    = 7
BOOL       = 2     BLP_ENTRY  = 8
RGB        = 3     ARTDEF_REF = 9
STRING     = 4     COLLECTION = 10
OBJECT     = 5     CURVE      = 11
                   TUPLE      = 12
```

---

## MaterialDesc_Standard2 (PBR Material)

112 bytes, polymorphic. Defines a physically-based rendering material with texture references:

```
Offset  Field                       Type                       Description
------  --------------------------  -------------------------  -----------
+ 8     m_fEmissiveStrength         float                      Emissive intensity
+12     m_eTintMode                 u32                        Tint mode enum
+16     m_uvTintColor               uint4 (4x u32)             Tint color (RGBA)
+32     m_bOpacity2UsesSecondUv     bool                       Second UV set for opacity
+40     m_pBaseColorTexture         BLP::BLPPtr<TextureEntry>  Albedo / diffuse
+48     m_pEmissiveTexture          BLP::BLPPtr<TextureEntry>  Emissive map
+56     m_pEmissiveRampTexture      BLP::BLPPtr<TextureEntry>  Emissive ramp
+64     m_pNormalTexture            BLP::BLPPtr<TextureEntry>  Normal map
+72     m_pOcclusionRoughMetal      BLP::BLPPtr<TextureEntry>  ORM (AO/Roughness/Metallic)
+80     m_pOpacityTexture           BLP::BLPPtr<TextureEntry>  Opacity map
+88     m_pOpacity2Texture          BLP::BLPPtr<TextureEntry>  Secondary opacity
+96     m_pTintsTexture             BLP::BLPPtr<TextureEntry>  Tint mask
+104    m_pTranslucencyTexture      BLP::BLPPtr<TextureEntry>  Translucency map
```

---

*Last updated: February 2026*
