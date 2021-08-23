
# Structures

## PPAK

| Type                       | Name            | Expected |
| -------------------------- | --------------- | -------- |
| char[4]                    | magic           | "PPAK"   |
| Version?                   | version         | 1 or 0   |
| Language[]?                | languages       |          |
| u16                        | texture_count   | > 0      |
| GameTexture[texture_count] | game_textures   |          |
| char[4]                    | mesh_magic      | "MPAK"   |
| u32                        | mesh_count      | > 0      |
| Mesh[mesh_count]           | meshes          |          |
| ScriptsVersion?            | scripts_version | 1 or 0   |
| u16                        | global_count    | > 0      |
| Global[global_count]       | globals         |          |
| u16                        | script_count    | > 0      |
| Script[scirpt_count]       | scripts         |          |
| u8[*]                      | domain/scene    |          | 

? - This only exists if it's magic is next. These default to 0.

## Version

| Type | Name    | Expected |
| ---- | ------- | -------- |
| u16  | magic   | 0xFDFD   |
| u16  | version | 0x0001   |

## Language

| Type                       | Name          | Expected |
| -------------------------- | ------------- | -------- |
| u16                        | magic         | 0xFFFF   |
| u16                        | id            | 1 or 2   |
| u32                        | size          | > 0      |
| u16                        | texture_count | > 0      |
| GameTexture[texture_count] | game_textures |          |

## GameTexture

This varies based on Version.

### Version 1

| Offset | Type        | Name         | Expected        |
| ------ | ----------- | ------------ | --------------- |
| 0x0000 | u32         | magic        | 0x31545820      |
| 0x0004 | u32         | size         |                 |
| 0x0008 | GameTexture | game_texture | (See Version 0) |

### Version 0

| Type           | Name              | Expected                   |
| -------------- | ----------------- | -------------------------- |
| u32            | element_id        | (ignored)                  |
| u32            | texture_handle    | (can be ignored)           |
| u32            | palette_handle    | (can be ignored)           |
| u32            | path_ptr          |                            |
| u32            | anim_ptr          |                            |
| f32            | density           | (can be ignored)           |
| u32            | visual_importance | (can be ignored)           |
| u32            | memory_importance | (can be ignored)           |
| u32            | unknown0          | ???                        |
| u32            | flags             | (can be ignored?)          |
| Path?          | path              | if path_ptr != 0           |
| AnimationInfo? | anim_info         | if anim_ptr != 0           |
| Texture[*]     | textures          | anim_info.frame_count OR 1 |

? - This exists based on previous values. See Expected.

## AnimationInfo

| Type   | Name        | Expected     |
| ------ | ----------- | ------------ |
| u32    | frame_count | >= 1         |
| f32    | start_frame | >= 0         |
| f32    | loop_frame  | >= 0         |
| f32    | start_time  |              |
| f32    | frame_rate  | Large        |
| u32    | play_mode   | See PlayMode |
| bool   | playing     | false        |
| u8[3]^ | _padding    |              |

^ This exists because of alignment.

## Texture

| Type      | Name       | Expected          |
| --------- | ---------- | ----------------- |
| u32       | element_id | (ignored)         |
| u32       | format     | See TextureFormat |
| u32       | type       | See TextureType   |
| u32       | flags      |                   |
| u32       | width      | > 0               |
| u32       | height     | > 0               |
| u32       | mipmaps    | >= 0              |
| u32       | _ignored0  | (ignored)         |
| u32       | _ignored1  | (ignored)         |
| u32       | _ignored2  | (ignored)         |
| u32       | lock_count | (can be ignored)  |
| Palette   | palette    | if format == PAL8 |
| u8[*]     | texture    |                   |

## Palette

| Type       | Name        | Expected            |
| ---------- | ----------- | ------------------- |
| u16        | has_palette | 0 or 1              |
| u32[0x100] | palette     | if has_palette != 0 |

## Path

| Type              | Name        | Expected                   |
| ----------------- | ----------- | -------------------------- |
| u16               | path_length | > 0                        |
| char[path_length] | path        | path[path_length - 1] == 0 |

## ScriptsVersion

| Type | Name    | Expected |
| ---- | ------- | -------- |
| u16  | magic   | 0xFCFC   |
| u16  | version | 0x0001   |

## Global

| Type     | Name   | Expected |
| -------- | ------ | -------- |
| Path     | path   |          |
| u32      | size   | > 0      |
| u8[size] | global |          |

## Script

| Type     | Name   | Expected |
| -------- | ------ | -------- |
| Path?    | path   |          |
| u32      | size   | > 0      |
| u8[size] | script |          |

? This will only exist if scripts_version == 1.

# Enums

## TextureFormat

| Name     | Value  |
| -------- | ------ |
| A8R8G8B8 | 0x0000 |
| R8G8B8   | 0x0001 |
| A4R4G4B4 | 0x0002 |
| A1R5G5B5 | 0x0003 |
| X1R5G5B5 | 0x0004 |
| R5G6B5   | 0x0005 |
| A8*      | 0x0006 |
| L8*      | 0x0007 |
| AL8*     | 0x0008 |
| DXT1     | 0x0009 |
| DXT3     | 0x000a |
| DXT5     | 0x000b |
| V8U8     | 0x000c |
| V16U16   | 0x000d |
| PAL8     | 0x000e |

`R5G5B5`, `A8`, `AL8`, and `V16U16` are never used. `L8` is treated as if it is `A8` (I think).

## TextureType

| Name         | Value  |
| ------------ | ------ |
| BITMAP       | 0x0000 |
| CUBEMAP      | 0x0001 |
| VOLUMEMAP*   | 0x0002 |
| DEPTHBUFFER* | 0x0003 |

The types marked with * are invalid inside of a PPAK file.