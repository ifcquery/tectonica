# Tectonica

Tectonica is a free desktop program for building and steel models: view, check, split, merge, edit and convert IFC files, together with steel parts, plant models, meshes, point clouds and terrain in one scene.

It is the successor of [IfcSplitAndMerge](https://github.com/ifcquery/IfcSplitAndMerge), and is built on the open source IFC library [IFC++](https://github.com/ifcquery/ifcplusplus).

![GlassShards, a glass high-rise with 122,144 products, cut open by a section plane in Tectonica](images/glass-shards-section.jpg)

## Our goal

We want Tectonica to be the best IFC tool on the market, and [IFC++](https://github.com/ifcquery/ifcplusplus) the best IFC toolkit for developers. You can help us get there.

**Does one of your files cause a problem? Does another IFC program show it better, or open it faster?** Then we want to know. Please open an [issue for Tectonica](https://github.com/ifcquery/tectonica/issues) or an [issue for IFC++](https://github.com/ifcquery/ifcplusplus/issues) and, if you can, attach the file. Issues are public, so only attach what you are allowed to share.

## Download

**[Releases](https://github.com/ifcquery/tectonica/releases)**: Windows and Linux, 64 bit.

- `Tectonica-<version>-win64.msi`: installer, with an entry in the start menu and in "Open with". It asks for which file types Tectonica should be the default program.
- `Tectonica-<version>-win64.zip`: unpack it anywhere and start `Tectonica.exe`, no installation and no administrator rights needed.
- `Tectonica-<version>-linux-x64.AppImage`: one file for Linux. Make it executable (`chmod +x`) and start it, no installation and no administrator rights needed.

Needed: Windows 10 or 11 (64 bit) and a graphics card with Direct3D 12. On Linux: Ubuntu 22.04 or newer (or another distribution with glibc 2.35 or newer) and a graphics card with Vulkan.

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

## Examples with public models

All models below are publicly available, so you can download them and try them yourself. The source of each model is listed under [Models in the examples](#models-in-the-examples). The times were measured with Tectonica 1.0.1 beta and 1.0.2, see [Loading times](#loading-times).

The first three models are written by C++ programs with [IFC++](https://github.com/ifcquery/ifcplusplus), without any modelling program. Model and source code are free to download.

### GlassShards: a glass high-rise with 122,144 products

IFC4X3, ifcZIP, 31 MB (136 MB unpacked), 1,544,853 entities. **Loaded in 2.6 s**, 1,848 MB memory at most.
Three shards of glass, 100 m high, on a real plot in Leipzig with its map coordinates: structure, facade, 649 rooms, and 39,335 connected ducts, pipes, trays and fittings. A design study of our own, not a project of the city. [Download](https://github.com/ifcquery/ifcplusplus/tree/master/examples/GlassShards)

<p align="center">
  <a href="https://github.com/ifcquery/ifcplusplus/tree/master/examples/GlassShards"><img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/GlassShards/GlassShards.jpg" width="100%" alt="Rendering: three glass shards with sharp edges and lit floors at dusk, seen from the crossing"></a>
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/GlassShards/GlassShards_court.jpg" width="49%" alt="Rendering: the crack between two shards, seen over the open river">
  <img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/GlassShards/GlassShards_office.jpg" width="49%" alt="Rendering: office floor in the sharp edge of the middle shard">
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/GlassShards/GlassShards_structure.jpg" width="49%" alt="Rendering: steel frame and floors around one concrete core, on piles">
  <img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/GlassShards/GlassShards_services.jpg" width="49%" alt="Rendering: all ducts, pipes and machines">
</p>
<p align="center"><sub>Renderings of the model, drawn from the meshes that IFC++ creates from the file. The light, the sky and the buildings in the background are added.</sub></p>

![The complete glass high-rise in Tectonica](images/glass-shards.jpg)

<p align="center"><sub>The same model in Tectonica</sub></p>

### OfficeTower: every floor, fully equipped

IFC4X3, ifcZIP, 28 MB (114 MB unpacked), 1,061,516 entities. **Loaded in 2.0 s**, 1,603 MB memory at most.
An office tower with 78,683 products: steel frame, facade units with solar modules, 987 desks, building services, a Japanese roof garden and the plaza. [Download](https://github.com/ifcquery/ifcplusplus/tree/master/examples/OfficeTower)

<p align="center">
  <a href="https://github.com/ifcquery/ifcplusplus/tree/master/examples/OfficeTower"><img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/OfficeTower/OfficeTower.jpg" width="100%" alt="Rendering: corner of the office tower with its lobby at dusk"></a>
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/OfficeTower/OfficeTower_garden.jpg" width="100%" alt="Rendering: roof garden in Japanese style at dusk">
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/OfficeTower/OfficeTower_office.jpg" width="49%" alt="Rendering: office floor with work places and meeting room">
  <img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/OfficeTower/OfficeTower_lobby.jpg" width="49%" alt="Rendering: lobby with reception and main stair">
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/OfficeTower/OfficeTower_structure.jpg" width="49%" alt="Rendering: steel frame at the corner that hangs on diagonals">
  <img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/OfficeTower/OfficeTower_services.jpg" width="49%" alt="Rendering: ducts, pipes and cable trays above the ceiling">
</p>
<p align="center"><sub>Renderings of the model, drawn from the meshes that IFC++ creates from the file. The light, the sky and the buildings in the background are added.</sub></p>

![Office tower cut open by a vertical section plane in Tectonica](images/office-tower-section.jpg)

<p align="center"><sub>The same model in Tectonica, with a vertical section plane</sub></p>

### IndustrialHall: steel to the last weld

IFC4X3, ifcZIP, 2.4 MB (13 MB unpacked), 172,502 entities. **Loaded in 0.7 s**, 391 MB memory at most.
A distribution hall of 120 m x 72 m with 22,633 products, among them 6,438 bolts and anchors and 4,832 welds. [Download](https://github.com/ifcquery/ifcplusplus/tree/master/examples/IndustrialHall)

<p align="center">
  <a href="https://github.com/ifcquery/ifcplusplus/tree/master/examples/IndustrialHall"><img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/IndustrialHall/IndustrialHall.png" width="100%" alt="Rendering: steel hall with offices and loading docks, the roof covering is hidden over the right part"></a>
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/IndustrialHall/IndustrialHall_frame_corner.png" width="32%" alt="Rendering: frame corner with haunch, end plate and bolts">
  <img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/IndustrialHall/IndustrialHall_column_base.png" width="32%" alt="Rendering: column base with anchor bolts and the reinforcement of the foundation">
  <img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/IndustrialHall/IndustrialHall_docks.png" width="32%" alt="Rendering: three loading docks">
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/ifcquery/ifcplusplus/2.7/examples/IndustrialHall/IndustrialHall_weld.png" width="66%" alt="Rendering: flange of a rafter at its end plate, without and with its welds">
</p>
<p align="center"><sub>Renderings of the model, drawn from the meshes that IFC++ creates from the file. Last row: a rafter at its end plate, without and with its welds.</sub></p>

![Inside a steel hall with frames, bracing and loading docks in Tectonica](images/industrial-hall.jpg)

<p align="center"><sub>The same model in Tectonica, seen from inside, the roof covering is hidden</sub></p>

### Sixty5: a 343 MB architecture model

![Sixty5 residential tower in Tectonica](images/sixty5.jpg)

IFC2X3, 343 MB, 4,411,761 entities. **Loaded in 1.0 s**, ready 1.5 s after the program start, 1,743 MB memory at most.
A residential tower with all walls, coverings, windows and furniture. Large single files are read in parallel and the geometry is created on all processor cores.

### Huldra: a complete offshore platform (AVEVA RVM)

![Huldra offshore platform from 69 RVM files in Tectonica](images/huldra.jpg)

69 RVM files (200 MB) with their attribute `.txt` files, 3,720,486 entities. **Loaded in 9.3 s**, 2,944 MB memory at most.
Structure, piping, mechanical, electrical, HVAC and safety of every area in one scene. Cylinders, elbows, dishes and snouts are built from the RVM primitives with their exact radii, and each element carries its attributes from the matching `.txt` file.

### Viadotto Acerno: bridge on an alignment (IFC 4.3)

![Viadotto Acerno bridge with alignment and terrain in Tectonica](images/acerno.jpg)

IFC4X3, 33 MB, 253,318 entities. **Loaded in 0.6 s**.
Deck, piers and terrain, placed along the horizontal and vertical alignment. The alignment segments are listed in the object tree and drawn as curves.

### S_Office: an office floor cut open

![Office floor cut open by a horizontal section plane in Tectonica](images/s-office-section.jpg)

IFC2X3, 31 MB, 551,377 entities. **Loaded in 0.73 s**, ready 1.4 s after the program start, 410 MB memory at most.
A horizontal section plane at 14.1 m opens the upper floor: desks, chairs, washrooms, the kitchen and the stair. Cut walls are hatched. The plane is dragged at its arrow or its height is typed in, and the current view is saved as an SVG or PDF drawing at a scale from 1:20 to 1:500.

### ARK NUS: a school storey in plan

![School building cut by a horizontal section plane in Tectonica](images/ark-nus-section.jpg)

IFC2X3, 57 MB, 944,908 entities. **Loaded in 0.69 s**, ready 1.3 s after the program start, 528 MB memory at most.
Cut through the lowest storey, the school shows its classrooms, door swings, stairs and the stepped auditorium. Section planes also go along the X or Y axis, on a clicked surface or perpendicular to an alignment, and the 2D view looks straight at the plane.

### LTU A-House: 3.4 million entities in 1 s (ifcZIP)

![LTU A-House university building with courtyards and terrain in Tectonica](images/ltu-a-house.jpg)

ifcZIP, 35 MB (181 MB unpacked), 3,359,171 entities. **Loaded in 1.03 s**, ready 1.5 s after the program start, 997 MB memory at most.
A university building with three courtyards, facades, roofs and the surrounding terrain, read straight from the compressed file.

### Motorway bridge with plates and bearings

![Motorway bridge model in Tectonica](images/bridge01.jpg)

15 MB, 296,938 entities. **Loaded in 0.6 s**.
Superstructure, abutments and road markings of a motorway bridge, with the storey structure and element names of the exporting program.

### Duplex apartment: openings cut into walls

![Duplex apartment with openings in Tectonica](images/duplex.jpg)

IFC2X3, 2.4 MB, 38,631 entities. **Loaded in 0.70 s**.
Doors and windows are cut into the walls with an own mesh boolean that handles faces lying in the same plane, which is the normal case for openings in walls and slabs.

### Split and merge, step by step

The S_Office building, split into one IFC file per storey, then the seven files loaded together and saved as one IFC file again. Project, site and building are written into every part, so each file is a complete IFC model.

**1. Split per storey.** Export tab, "One file for each storey": seven files with 46 MB together (Elevator Base, Basement Level, Ground Floor, 1st to 3rd Floor, Roof Level).

![Export tab with one file for each storey](images/s-office-export.jpg)

**2. Each storey on its own.** The 3rd floor with its desks, meeting rooms and ceilings as its own IFC file: 185,157 entities, loaded in 0.57 s. The tree shows project, site, building and the one storey.

![3rd Floor of S_Office as its own IFC file](images/s-office-floor3.jpg)

**3. Load the parts together.** All seven files dropped onto the window load in 0.81 s and show the complete building again. `Ctrl+S` saves everything that is loaded as one IFC file. Project, site and building, which every part contains, are written only once.

![Seven storey files of S_Office loaded together](images/s-office-7.jpg)

**4. The merged file.** Loaded on its own: 47 MB, 848,784 entities, one building with seven storeys in the tree, loaded in 0.64 s. It has the same 2,854 building elements as the original model.

![The merged S_Office file loaded on its own](images/s-office-merged.jpg)

Other ways to split: selected objects (picked in the 3D view, in the object tree, or found by a search), one file for each class, and without the shape of IfcSite, to leave a large terrain out of the parts.

### Loading times

"Loaded" is the time Tectonica writes into its log for reading the file and creating all geometry. "Ready" is measured from the program start until the processor is idle with the model on the screen.

| Model | Format | Size | Entities | Loaded | Ready | Peak memory |
|---|---|--:|--:|--:|--:|--:|
| Sixty5 architecture | IFC2X3 | 343 MB | 4,411,761 | 1.02 s | 1.5 s | 1,743 MB |
| LTU A-House | ifcZIP | 35 MB (181 MB) | 3,359,171 | 1.03 s | 1.5 s | 997 MB |
| Holter Tower | ifcZIP | 31 MB (177 MB) | 2,807,768 | 1.74 s | 2.7 s | 1,256 MB |
| GlassShards \* | ifcZIP | 31 MB (136 MB) | 1,544,853 | 2.57 s | 3.5 s | 1,848 MB |
| OfficeTower \* | ifcZIP | 28 MB (114 MB) | 1,061,516 | 1.98 s | 3.2 s | 1,603 MB |
| IndustrialHall \* | ifcZIP | 2.4 MB (13 MB) | 172,502 | 0.68 s | 2.0 s | 391 MB |
| Huldra platform, 69 files | RVM + TXT | 200 MB | 3,720,486 | 9.26 s | 9.9 s | 2,944 MB |
| ARK NUS school building | IFC2X3 | 57 MB | 944,908 | 0.69 s | 1.3 s | 528 MB |
| Viadotto Acerno | IFC4X3 | 33 MB | 253,318 | 0.63 s | 1.3 s | 367 MB |
| S_Office | IFC2X3 | 31 MB | 551,377 | 0.73 s | 1.4 s | 410 MB |
| S_Office, 7 storey files | IFC4X3 | 46 MB | 849,258 | 0.81 s | 1.3 s | 456 MB |
| S_Office, merged again | IFC4X3 | 47 MB | 848,784 | 0.64 s | 1.2 s | 480 MB |
| IFC bridge model 01 | IFC | 15 MB | 296,938 | 0.61 s | 1.3 s | 306 MB |
| Duplex apartment | IFC2X3 | 2.4 MB | 38,631 | 0.70 s | 1.5 s | 249 MB |

Second run of each model, so the file comes from the disk cache. Measured on 21 December 2026 with Tectonica 1.0.1 beta on a laptop: AMD Ryzen 9 7940HS (8 cores), NVIDIA GeForce RTX 4070 Laptop GPU, Windows 11.

\* Measured on 29 December 2026 with Tectonica 1.0.2 on the same laptop, median of several runs, highest peak memory.

## File formats

| Format | Read | Write |
|---|---|---|
| IFC (`.ifc`, `.ifcZIP`), IFC2X to IFC4X3 | yes | yes, IFC4X3_ADD2 |
| ifcXML (`.ifcxml`), IFC2X3 and IFC4 | yes | yes, IFC4 |
| glTF binary (`.glb`) | yes | yes |
| VTK (`.vtk`, `.vtp`, `.vtu`, `.vts`, `.vti`, `.vtr`, `.vtm`, `.pvd`) | yes | `.vtp` |
| DXF (`.dxf`): drawings and surfaces, also as 2D view | yes | |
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

If you need a customised version, for example another file format, a check for your own rules, a connection to your systems or a version under your own name, contact us through info at ifcquery.com

The source code of Tectonica is available under a paid agreement, as a basis for your own application.

Questions and bug reports: [Issues](https://github.com/ifcquery/tectonica/issues).

## Models in the examples

- Sixty5 (SDK S1): buildingSMART International Community Sample Test Files, CC BY 4.0, mirrored by the [IFC-Bench](https://huggingface.co/datasets/sylvainHellin/ifc-bench) dataset.
- Duplex Apartment: buildingSMART International (2020), [Community Sample Test Files](https://github.com/buildingsmart-community/Community-Sample-Test-Files), CC BY 4.0.
- Huldra 3D model: &copy; Equinor ASA, published under the [Equinor open data licence for Huldra](https://github.com/equinor/rvmsharp/blob/master/TestSamples/Huldra/Equinor_open_data_sharing_license_-_Huldra.pdf). Equinor does not sponsor or endorse Tectonica.
- Viadotto Acerno, Holter Tower, LTU A-House, ARK NUS school building, S_Office Integrated Design and IFC bridge model 01: public test models in the [web-ifc repository](https://github.com/ThatOpen/engine_web-ifc/tree/main/tests/ifcfiles/public).
- GlassShards, OfficeTower and IndustrialHall: [examples of IFC++](https://github.com/ifcquery/ifcplusplus/tree/master/examples), MIT license. Outlines of the neighbouring buildings in GlassShards: GeoSN, [dl-de/by-2-0](https://www.govdata.de/dl-de/by-2-0).

The screenshots show these models as Tectonica displays them; the models were not changed. The renderings of GlassShards, OfficeTower and IndustrialHall are from the IFC++ repository. The split and merged S_Office files were made with Tectonica from the original model.

## License

Tectonica is free to use, for private and for commercial work. It may be passed on unchanged and free of charge, but not sold or included in other products without written permission. Versions 1.0.0 and 1.0.1 were published under the MIT license, which continues to apply to them. The license, the list of software used by Tectonica (`THIRD_PARTY.md`) and the full license texts (folder `licenses`) are part of each download.

IFC is a standard of buildingSMART International. Names of other file formats and products are trademarks of their owners and are used only to describe which files can be read or written. Tectonica is not connected with or endorsed by these owners.
