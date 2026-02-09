# Resources

A curated collection of external references, tools, and documentation relevant to BLP Studio and Civilization VII modding.

---

## BLP & Civilization VII Modding

| Resource | Description |
|----------|-------------|
| [BLP - Civilization VI Wiki (Fandom)](https://civ6.fandom.com/wiki/BLP) | Community-documented BLP file format reference, largely applicable to Civ VII |
| [CivFanatics - Civ VII Downloads](https://forums.civfanatics.com/resources/categories/civilization-vii-downloads.181/) | Central hub for Civilization VII mods and tools |
| [CivFanatics - Creation & Customization](https://forums.civfanatics.com/forums/civ-7-creation-customization.661/) | Forum for Civ VII modding discussion, tutorials, and help |
| [CivFanatics - "What are BLP files?"](https://forums.civfanatics.com/threads/what-are-blp-files.632145/) | Community thread explaining BLP files and their role in Civilization games |
| [CivFanatics - Civ 7 Mod Dev](https://forums.civfanatics.com/threads/civilization-7-mod-dev.691874/) | Civilization VII mod development discussion thread |

---

## Oodle Compression

Civilization VII uses Oodle Kraken compression for many of its assets. BLP Studio requires `oo2core_9_win64.dll` to decompress them.

| Resource | Description |
|----------|-------------|
| [Oodle Compression (RAD Game Tools)](https://www.radgametools.com/oodle.htm) | Official Oodle product page and overview |
| [Oodle Data Compressors](https://www.radgametools.com/oodlecompressors.htm) | Technical details on Oodle compressor variants (Kraken, Leviathan, Mermaid, Selkie) |
| [Oodle Kraken](https://www.radgametools.com/oodlekraken.htm) | Kraken-specific documentation - the compressor used by Civ VII |
| [Oodle Texture Compression](https://www.radgametools.com/oodletexture.htm) | Oodle Texture for BCn encoding optimization |
| [Oodle Development History](https://www.radgametools.com/oodlehist.htm) | Version history and changelog for Oodle releases |

---

## DDS & Texture Formats

| Resource | Description |
|----------|-------------|
| [DDS Programming Guide (Microsoft)](https://learn.microsoft.com/en-us/windows/win32/direct3ddds/dx-graphics-dds-pguide) | Official Microsoft guide for the DDS file format |
| [DDS Format Reference (Microsoft)](https://learn.microsoft.com/en-us/windows/win32/direct3ddds/dx-graphics-dds) | DDS header structures and format specification |
| [DXGI_FORMAT Enum (Microsoft)](https://learn.microsoft.com/en-us/windows/win32/api/dxgiformat/ne-dxgiformat-dxgi_format) | Complete list of DXGI format values used in DDS DX10 headers |
| [DirectXTex (GitHub)](https://github.com/microsoft/DirectXTex) | Microsoft's open-source texture processing library (texconv, texdiag, DDSView) |
| [DirectDraw Surface (Wikipedia)](https://en.wikipedia.org/wiki/DirectDraw_Surface) | General overview of the DDS format and its history |

---

## DDS Editing Tools

| Tool | Platform | Description |
|------|----------|-------------|
| [GIMP](https://www.gimp.org/) | Windows, macOS, Linux | Free image editor with built-in DDS support (2.10+) |
| [Paint.NET](https://www.getpaint.net/) | Windows | Free image editor with DDS plugin available |
| [Intel Texture Works](https://www.intel.com/content/www/us/en/developer/articles/tool/intel-texture-works-plugin.html) | Photoshop plugin | BCn compression plugin for Adobe Photoshop |
| [texconv (DirectXTex)](https://github.com/microsoft/DirectXTex/wiki/Texconv) | Windows CLI | Command-line DDS conversion and mipmap generation |
| [NVIDIA Texture Tools Exporter](https://developer.nvidia.com/texture-tools-exporter) | Windows, Photoshop plugin | DDS export with BCn compression and mipmap generation |

---

## Wwise Audio (SoundBanks)

Civilization VII uses Audiokinetic Wwise for its audio system. Sound assets in BLP files are packaged as `.bnk` SoundBank files.

| Resource | Description |
|----------|-------------|
| [Audiokinetic Wwise](https://www.audiokinetic.com/en/wwise/overview/) | Official Wwise product page |
| [wwiser (GitHub)](https://github.com/bnnm/wwiser) | Open-source Wwise `.bnk` explorer and audio event simulator |
| [BNKEditor (GitHub)](https://github.com/marieismywaifu/BNKEditor) | Tool for editing sounds inside Wwise SoundBank files |
| [Wwise SoundBank Format](https://bobdoleowndu.github.io/mgsv/documentation/soundswapping.html) | Community documentation on the BNK file structure (BKHD, DIDX, DATA sections) |

---

## Coherent GameFace (UI Engine)

Civilization VII uses Coherent GameFace (cohtml) as its UI engine, rendering the game's interface with HTML, CSS, and JavaScript.

| Resource | Description |
|----------|-------------|
| [Coherent GameFace Overview](https://docs.coherent-labs.com/cpp-gameface/what_is_gfp/overview/) | Official GameFace documentation and architecture overview |
| [Coherent GameFace Features](https://coherent-labs.com/all-features-gameface/) | Complete feature list for the GameFace UI middleware |
| [GameUIComponents (GitHub)](https://github.com/CoherentLabs/GameUIComponents) | Open-source UI component library from Coherent Labs |

---

## Community & Support

| Resource | Description |
|----------|-------------|
| [BLP Studio Issues (GitHub)](https://github.com/ghost-ng/blp-studio/issues) | Report bugs and request features |
| [BLP Studio Releases](https://github.com/ghost-ng/blp-studio/releases) | Download the latest version of BLP Studio |
| [Steam Community - Civ VII Mods](https://steamcommunity.com/app/1295660/discussions/0/598520335012279928/) | Steam discussion forum for Civilization VII modding |

---

*Last updated: February 2026*
