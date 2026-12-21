# Tectonica

Tectonica is a free desktop program for building and steel models: view, check, split, merge, edit and convert IFC files, together with steel parts, plant models, meshes, point clouds and terrain in one scene.

It is the successor of [IfcSplitAndMerge](https://github.com/ifcquery/IfcSplitAndMerge), and is built on the open source IFC library [IFC++](https://github.com/ifcquery/ifcplusplus).

## Download

**[Releases](https://github.com/ifcquery/tectonica/releases)**: Windows, 64 bit.

- `Tectonica-<version>-win64.msi`: installer, with an entry in the start menu.
- `Tectonica-<version>-win64.zip`: unpack it anywhere and start `Tectonica.exe`, no installation and no administrator rights needed.

Needed: Windows 10 or 11 (64 bit) and a graphics card with Direct3D 12.

## First steps

1. Drag one or more files onto the window. Dropped on the upper half, they replace the open models; on the lower half, they are added to the scene. Files can also be opened from the File menu or given on the command line (`Tectonica.exe model.ifc`).
2. Navigate with the mouse or the navigation cube at the top right. The strip below the cube holds the view tools: zoom to all (`Home`), show all, area selection, visible parts, storeys, walking, terrain (`T`), measuring (`M`), section planes and the parallel projection (`O`).
3. Click a part to select it. A small bar with the matching tools appears at the click; a right click shows all tools for the selection.
4. The column on the right has the tabs **Model** (object tree, search, properties), **Check**, **Edit** and **Export**. `Tab` hides the column to give the 3D view the whole window.

The File menu beside the logo opens files, saves the selection (or everything that is loaded) as a new IFC file (`Ctrl+S`), and holds the export and the settings, including the language (English or German).

## Features

- **Viewing:** several models in one scene, placed by their map coordinates; object tree with search by name, class, GlobalId or `#id`, and optionally in property sets, quantities, attributes, materials, types and classifications; properties of the selection; section planes, 2D drawings as SVG or PDF, measuring, walking, storeys, saved views, alignments of roads and railways
- **Split and merge:** export of selected objects with everything that belongs to them, one file per storey or per class, merging of several models into one IFC file
- **Checking:** BCF issues (files and BCF server), IDS rules, clash check, comparison of two models, tables with filters and sums (CSV, XLSX), map coordinates
- **Editing:** change, move and delete objects with undo; weld suggestions between steel parts, written as IFC welds. IFC files are written as IFC4X3_ADD2
- **Steel parts (DSTV NC):** parts with holes, contours, marks and dimensions, laid out in rows; a 2D view from each side; the data of a line, hole or contour is shown at the mouse pointer
- **Terrain:** elevation and map pictures of public map services
- **Heat flow and structural design (experimental):** rough estimates, no replacement for a calculation that follows a standard
- **Many models at once:** hundreds of files can be loaded together into one scene

## File formats

| Format | Read | Write |
|---|---|---|
| IFC (`.ifc`, `.ifcZIP`), IFC2X to IFC4X3 | yes | yes, IFC4X3_ADD2 |
| ifcXML (`.ifcxml`), IFC2X3 and IFC4 | yes | yes, IFC4 |
| glTF binary (`.glb`) | yes | yes |
| VTK (`.vtk`, `.vtp`, `.vtu`, `.vts`, `.vti`, `.vtr`, `.vtm`, `.pvd`) | yes | `.vtp` |
| OBJ, STL, PLY | yes | |
| AVEVA RVM (`.rvm`) with attribute `.txt` | yes | |
| DSTV NC (`.nc`, `.nc1`) | yes | |
| Point clouds: LAS, LAZ, COPC, PLY, XYZ, PTS | yes | |
| LandXML (surfaces and alignments) | yes | |
| BCF | issues and viewpoints | issues |
| IDS | rules | results as BCF |
| CSV, XLSX, SVG, PDF | | tables, 2D drawings |

Every reader and writer is written new from the published specification of the format, or for undocumented formats from an own analysis of sample files. What a file contains that is not read is listed in the messages after loading (button "Log" in the status bar).

Planned: XKT, E57, USD, I3S, DWG, RVT, JT and STEP.

## Privacy

Tectonica works offline. It uses the internet only if you ask for it: the map services then learn the location of the model, and a BCF server gets the issues you send to it.

## In the web browser: xeoIFC

For viewing and converting IFC models in the browser without installation, see [xeoIFC](https://xeofoundry.github.io/xeoIFC/).

## Customised versions and project work

If you need a customised version, for example another file format, a check for your own rules, a connection to your systems or a version under your own name, contact us through [www.ifcquery.com](https://www.ifcquery.com).

Questions and bug reports: [Issues](https://github.com/ifcquery/tectonica/issues).

## License

Tectonica is under the MIT license. The license, the list of software used by Tectonica (`THIRD_PARTY.md`) and the full license texts (folder `licenses`) are part of each download.

IFC is a standard of buildingSMART International. Names of other file formats and products are trademarks of their owners and are used only to describe which files can be read or written. Tectonica is not connected with or endorsed by these owners.
