# BLP Studio Wiki

This is the GitHub wiki repository for [BLP Studio](https://github.com/ghost-ng/blp-studio).

## Repository

- **Source repo**: https://github.com/ghost-ng/blp-studio
- **Wiki**: https://github.com/ghost-ng/blp-studio/wiki
- **Wiki git remote**: https://github.com/ghost-ng/blp-studio.wiki.git

## Structure

GitHub wiki pages are Markdown files at the repo root. Filenames use hyphens (e.g., `Getting-Started.md` renders as "Getting Started"). `Home.md` is the wiki landing page.

## Pages

- `Home.md` - Landing page, feature overview, quick start
- `Getting-Started.md` - Installation, interface guide, settings, keyboard shortcuts
- `BLP-Format-Specification.md` - BLP binary format reference (header, stripes, allocation table, types)
- `DDS-Textures-Guide.md` - DDS formats, DDS Viewer, texture replacement workflow
- `Modding-Workflow.md` - Install to Game, Export as Mod, Export CIVBIG workflows
- `Technical-Specs.md` - Deep binary specs, type system, CIVBIG format, loading architecture
- `Troubleshooting.md` - Common issues and solutions
- `Resources.md` - External links (Oodle, DDS specs, CivFanatics, tools)

## Conventions

- Use `[[Page Name]]` wiki-style links between pages (not `[text](File.md)` markdown links)
- All content must be verified against the actual blp-studio source code
- BLP file paths use `<GameRoot>\Base\...` and `<GameRoot>\DLC\<name>\...` structure
- Asset replacement and save operations require experimental features enabled in Settings
