<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Engine--Unicol--Polycol--polycol_tracegeometry) | [Up](Home) | [Next](Include--Frontend--frontend)

# archivedata

Source: `Include/Frontend/archivedata.h`

## Data

### struct ArchiveMapEntry

```c
struct ArchiveMapEntry
```

One entry of the resource map (g_frontendResourceScreens, 12 bytes): the entry's offset in the archive data and size, and the buffer it was loaded into (0 while not loaded).

Behavior:

- Locates one screen resource inside the menu archive and tracks the buffer holding it once the resource loader has read it in.

### struct ArchiveTextIndexEntry

```c
struct ArchiveTextIndexEntry
```

One entry of the text index (the section table of the string archive, 8 bytes): where the section of NUL-separated strings starts, relative to the archive base, and how many strings it holds.

Behavior:

- Describes the string section of one language, so a text lookup knows where that language's strings begin and how many exist.

### struct ArchiveFontRecord

```c
struct ArchiveFontRecord
```

One font record of the archive (32 bytes, read at ROM header word 2; three fonts): the glyph cell width, the count of bitmaps, and where the font's 0x60 glyph records and the bitmap sizes sit. The halfwords at 0xA, 0xC and 0x10 (spacing, line height) are read by Node_GetFontVerticalOffset, Node_GetFontLineHeight and Node_GetFontLetterSpacing; bytes 0..7, 0x12 and the word at 0x1C have no reader.

Behavior:

- Gives the font metrics that text layout reads for one archive font, and where its glyph records and bitmap sizes sit.

### struct _sm_texture_element

```c
struct _sm_texture_element
```

One texture of the resource's texture table (28 bytes).

Behavior:

- Describes one menu texture, its pixel format, size and where its image and palette data sit in the archive, plus the video memory image it was loaded into.

### struct t_char

```c
struct t_char
```

One cached glyph image (44 bytes).

Behavior:

- Holds a rendered glyph image of an open font together with its use timer, so the font can reuse or evict it.

### struct _sm_font

```c
struct _sm_font
```

One open font (0x49C bytes): its 96 glyphs, their cached images per clut and its font table entry.

Behavior:

- Represents a font that the menu resource has opened, giving text drawing the glyph records, glyph bitmaps and cached images it needs.

### struct t_res_header

```c
struct t_res_header
```

The resource file header (0x54 bytes): where each table sits in the file and how long it is.

Behavior:

- Gives the offset and length of every table in the menu resource file, which the resource loader reads once when it opens the archive.

### struct t_resource

```c
struct t_resource
```

The open menu resource (g_frontendResourceState, 0x2A8 bytes).

Behavior:

- Holds the state of the open menu resource file, its header, textures, fonts, languages, strings and screens, and the reference counts that decide when a screen can be freed.

## Functions

None.

---

## Related

- Uses: [active](Include--Common--active), [archive_chunk_images](Include--Common--archive_chunk_images), [menu_options_and_results](Include--Common--menu_options_and_results), [menu_screen_elements](Include--Common--menu_screen_elements), [name](Include--Common--name), [pak_player_panel](Include--Common--pak_player_panel), [resultsoptionsscreen](Include--Common--resultsoptionsscreen), [runtime_declarations](Include--Common--runtime_declarations), [texture](Include--Common--texture), [Include/Frontend/frontend](Include--Frontend--frontend), [layout](Include--Frontend--layout), [results_player_panels](Include--Frontend--results_player_panels), [types](Include--types)
- Used By: [Source/Achieve/results](Source--Achieve--results), [match_options](Source--Frontend--match_options), [menu_choice](Source--Frontend--menu_choice), [menu_image](Source--Frontend--menu_image), [node](Source--Frontend--node), [pakprofile](Source--Frontend--pakprofile), [Source/Frontend/results](Source--Frontend--results), [choice](Source--Menu--choice), [pakinterfacescreen](Source--Ui--Tsmos--Screens--pakinterfacescreen), [scenariosetupscreen](Source--Ui--Tsmos--Screens--scenariosetupscreen), [smp_overlay](Source--Ui--Tsmos--Smp--smp_overlay)
- Related Blobs: none
