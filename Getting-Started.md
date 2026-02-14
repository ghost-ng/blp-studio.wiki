# Getting Started with BLP Studio

Welcome to BLP Studio, a specialized tool for browsing and extracting assets from Civilization VII's `.blp` (Binary Library Package) files.

## Installation

### Download
BLP Studio is distributed as a portable executable. No installation is required.

1. Download `BLPStudio.exe` from the [Releases](https://github.com/ghost-ng/blp-studio/releases) page
2. Save it to any folder on your computer
3. Double-click to launch

### System Requirements
- **Operating System**: Windows 10 or Windows 11 (x64)
- **Civilization VII**: Installed via Steam for automatic game file detection (optional)
- **Oodle Compression DLL**: Required for texture decompression

### Oodle DLL Setup
BLP Studio requires the Oodle compression library (`oo2core_9_win64.dll`) to decompress textures.

**Automatic Detection** (Recommended):
If you have Civilization VII installed via Steam, BLP Studio will automatically locate the DLL in your game installation directory.

**Manual Setup**:
If auto-detection fails or you're using a non-Steam installation:
1. Locate `oo2core_9_win64.dll` in your Civilization VII installation directory (check under `Binaries\Win64\`)
2. Copy it to the same folder as `BLPStudio.exe`

The typical game installation path is:
```
C:\Program Files (x86)\Steam\steamapps\common\Sid Meier's Civilization VII\
```

## Opening a BLP File

### Method 1: File Menu
1. Click **File > Open BLP** or press `Ctrl+O`
2. Navigate to the BLP file location
3. Select the `.blp` file and click **Open**

### Method 2: Drag and Drop
Simply drag a `.blp` file from Windows Explorer and drop it into the BLP Studio window.

### Method 3: Recent Files
Click **File** in the menu bar to see recently opened files. Click any file to reopen it quickly.

### Where to Find BLP Files

Civilization VII stores BLP files across several directories depending on the content source. All BLP directories follow the same `Platforms\Windows\BLPs\` structure with an adjacent `SHARED_DATA` folder for external asset data.

#### Base Game
```
<GameRoot>\Base\Platforms\Windows\BLPs\
<GameRoot>\Base\Platforms\Windows\BLPs\SHARED_DATA\
```
Contains the core game assets: materials, standard assets, scripts, UI, and VFX packages.

#### DLC Content
Each DLC has its own BLP directory:
```
<GameRoot>\DLC\<dlc-name>\Platforms\Windows\BLPs\
<GameRoot>\DLC\<dlc-name>\Platforms\Windows\BLPs\SHARED_DATA\
```

Examples of DLC directories:
```
<GameRoot>\DLC\boot-shell\Platforms\Windows\BLPs\
<GameRoot>\DLC\friedrich-xerxes-alt-shell\Platforms\Windows\BLPs\
<GameRoot>\DLC\ada-lovelace-shell\Platforms\Windows\BLPs\
<GameRoot>\DLC\ashoka-himiko-alt-shell\Platforms\Windows\BLPs\
```

#### Default Game Root
The default Steam installation path (`<GameRoot>`) is:
```
C:\Program Files (x86)\Steam\steamapps\common\Sid Meier's Civilization VII
```

> **Tip:** When you open a BLP file from any of these locations, BLP Studio automatically detects the game root and resolves SHARED_DATA paths for asset previewing.

## BLP File Families

Civilization VII organizes assets into multiple BLP packages based on content type and quality level.

### Material Packages (Textures)
**Material_*.blp** (16 files)
- Contains textures: diffuse maps, normal maps, roughness maps, metallic maps, etc.
- Full-resolution textures for standard quality settings

**Material_*_Low.blp** (16 files)
- Lower-resolution variants of textures
- Used on lower quality settings to reduce memory usage

### StandardAsset Packages (Meshes, Animations, Sounds)
**StandardAsset_*.blp** (8 files)
- Contains 3D meshes, skeletal animations, skeletons, audio files, and other game assets
- Standard quality level

**StandardAsset_*_High.blp** (8 files)
- Higher-quality mesh variants with more geometry detail
- Used on high/ultra graphics settings

**StandardAsset_*_Low.blp** (8 files)
- Lower-quality mesh variants with reduced polygon counts
- Used on low graphics settings or for distant LODs

### Specialized Packages
**Script.blp**
- Game scripts and logic files

**UI.blp**
- User interface assets (icons, backgrounds, UI textures)

**VFX.blp** and **VFX_High.blp**
- Visual effects assets (particle textures, effect meshes)

## The Interface

BLP Studio's interface is divided into several key areas:

### Toolbar (Top)
- **Open BLP**: Open a BLP file for browsing
- **Extract All**: Extract all assets from the current BLP file to DDS/raw format
- **Manifest**: Export the asset list as a JSON file
- **.dep**: Export a dependency file for the current BLP
- **Save** (dropdown): Appears when replacements are queued (requires experimental features). Options: Install to Game, Export as Mod, Export CIVBIG Files
- **Restore Backups (N)**: Appears when `.blpstudio.bak` files exist from previous Install to Game operations
- **Theme Toggle**: Switch between dark and light themes (sun/moon icon)
- **Settings**: Open the settings dialog (gear icon)

### Left Panel: Asset Tree
- Displays all assets in the currently opened BLP file, grouped by type (Textures, Blobs, GPU Buffers, Sounds)
- **Search Box**: Filter assets by name in real time (type to search)
- **Collapsible Groups**: Expand or collapse each asset type group
- **View Mode Toggle**: Switch between list view and grid view (with thumbnails)
- **Multi-Select**: Use `Ctrl+Click` or `Shift+Click` to select multiple assets for batch export
- **Resizable**: Drag the panel border to resize

### Center Panel: Preview Area
- **Texture Preview**: Visual preview of selected texture assets with checkerboard transparency
- **Zoom Controls**: Scroll wheel to zoom, double-click to zoom 2x, Fit and 1:1 preset buttons
- **Pixel Grid Overlay**: Selectable grid size for pixel-level inspection
- **Color Inspector**: Click any pixel to see its RGBA values (hex and decimal)
- **Magnifier Loupe**: Hold `Ctrl` and hover to magnify a region
- **Non-Texture Previews**: Heightmap visualization, animation timeline, audio player, hex dump
- **Replace / Revert / Extract buttons**: Appear for the selected asset (Replace/Revert require experimental features)

### Right Panel: Properties
- **Asset Info**: Name, type, and game URI (e.g., `blp:asset_name`)
- **Texture Details** (when a texture is selected):
  - Width and height
  - Mipmap count
  - DXGI format name and numeric ID
- **Metadata**: All additional fields from the BLP manifest
- **Source Info**: BLP filename and SHARED_DATA path

### Status Bar (Bottom)
- **Status Message**: Current operation or loading status
- **Progress Bar**: Animated progress during loading and extraction
- **BLP Filename**: Name of the currently open file
- **Asset Count**: Total number of assets in the file
- **Oodle Status**: Shows "Oodle: OK" (green) or "Oodle: N/A" (yellow)
- **SHARED_DATA Status**: Shows file count and path (clickable to open in explorer)

## Browsing Assets

### Viewing an Asset
1. Click on any asset in the left panel asset tree
2. The center panel will display a preview (for supported asset types)
3. The right panel will show metadata and properties

### Filtering by Type
Assets are automatically organized into collapsible groups:
- **Textures**: GPU texture assets (BCn compressed)
- **Blobs**: Binary data (animations, skeletons, heightmaps, audio clips)
- **GPU Buffers**: Vertex and index buffer data
- **Sounds**: Wwise sound bank files

Click a group header to expand or collapse it. Each group shows its asset count.

### Searching for Assets
Use the **Search Box** above the asset tree:
1. Click in the search box
2. Type part of the asset name
3. The tree will filter to show only matching assets
4. Clear the search box to show all assets again

### Context Menu (Right-Click)
Right-click on texture assets in the tree to access additional options:
- **Open in DDS Viewer**: Open the texture in the built-in DDS viewer for detailed inspection
- **Export as PNG**: Export the texture as a PNG file
- **Export as JPG**: Export the texture as a JPEG file

## Extracting Assets

### Extract a Single Asset
1. Select the asset in the tree
2. Right-click and choose an export format (PNG, JPG, or raw)
3. Choose a destination folder
4. The asset will be saved with its original name

### Extract All Assets
1. Click the **Extract All** button in the toolbar
2. Choose a destination folder
3. Assets are extracted into subdirectories by type: `textures/` (as DDS), `blobs/`, `gpu/`, and `sounds/`

### Export Settings
The export format and quality can be configured in the Settings dialog:
- **PNG**: Lossless compression, supports transparency, larger file size
- **JPG**: Lossy compression, smaller file size, configurable quality (1-100)

## Settings

Access the Settings dialog via **View > Settings** or press `Ctrl+,`.

### Appearance
- **Theme**: Choose between **Dark** and **Light** modes

### Export
- **Default image format**: PNG or JPG for texture exports
- **JPEG quality**: Slider (10-100%) controlling lossy compression quality

### DDS Viewer
- **Default background**: Checkerboard, Black, or White backdrop for texture previews

### Saving
- **Oodle compression**: Controls compression when writing CIVBIG files
  - **Auto** (recommended): Match the original file's compression state
  - **Always**: Force Oodle Kraken compression on all output
  - **Never**: Write uncompressed data (faster, larger files)

### Advanced
- **Enable experimental features**: Unlocks asset replacement and all save/export operations (Install to Game, Export as Mod, Export CIVBIG Files). When disabled, only browsing and extraction are available.

Settings persist between sessions automatically.

## Keyboard Shortcuts

Learn these shortcuts to work more efficiently:

| Shortcut | Action |
|----------|--------|
| `Ctrl+O` | Open BLP file |
| `Ctrl+D` | Open DDS file |
| `Ctrl+Shift+T` | Toggle theme (Dark/Light) |
| `Ctrl+,` | Open Settings dialog |
| `Escape` | Close current dialog |

## Next Steps

Now that you're familiar with the basics:

1. **Explore Sample Files**: Open `UI.blp` or `Material.blp` from the game directory
2. **Browse Textures**: Expand the Textures group in the asset tree, then click any texture to preview it
3. **Extract Assets**: Try extracting a few textures to see the export process
4. **Customize Settings**: Adjust the theme and export settings to match your workflow

For more advanced topics, see:
- [[Modding Workflow]] - Complete guide to replacing assets and creating mods
- [[DDS Textures Guide]] - Working with DDS texture formats
- [[Troubleshooting]] - Common issues and solutions

## Getting Help

If you encounter issues:
- Check the [[Troubleshooting]] guide
- Report bugs on the [GitHub Issues](https://github.com/ghost-ng/blp-studio/issues) page
