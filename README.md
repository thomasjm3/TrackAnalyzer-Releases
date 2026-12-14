# TrackAnalyzer

**TrackAnalyzer** is a native macOS application for hikers, backpackers, mountaineers, and outdoor enthusiasts who want to store, analyze, edit, compare, and organize GPS tracks in greater detail than is available in many mapping applications.

Import recorded activities, explore routes on interactive maps, correct GPS and elevation data, create new routes and waypoints, and compare detailed performance statistics — all within a single application.

TrackAnalyzer is designed to store thousands of tracks and waypoints in a database.  You can view and search through tracks based on various criteria such as name, date, length, duration, elevation gain, maximum elevation and location.

[Download TrackAnalyzer](../../releases/latest)

[View TrackAnalyzer User Guide](https://thomasjm3.github.io/TrackAnalyzer-User-Guide)

---

## Features

### 📍 GPX Import and Export

- Import GPX 1.1, KML or GeoJSON files from GPS devices, watches, hiking apps, and mapping applications.
- Import one or more files, including files containing multiple tracks or waypoints.
- Transfer data using the Garmin transfer tools with compatible connected devices.
- Export individual or multiple selected tracks and waypoints to a GPX file, including the latest edits.

### 🗺️ Interactive Maps

- Choose from five map styles: Standard, Hybrid satellite, Hybrid 3D terrain, USGS Topo, and USGS Contours.
- Pan, zoom, and rotate the map, or adjust the viewing angle in Hybrid 3D mode.
- Select tracks directly on the map or from the sidebar.
- Show or hide waypoints and customize track colors and solid or dashed line styles.
- Use Hike Clusters to group nearby hike starting locations and explore large track collections geographically.

### 📈 Detailed Track Statistics

- Total distance and elapsed time.
- Gross elevation gain, gross elevation loss, net elevation gain, and maximum and minimum elevation.
- Moving time, stopped time, average moving speed, and average overall speed.
- Statistics for an entire track or a selected segment.

### ⛰️ Mountaineering Mode

Designed specifically for summit-oriented hikes and climbs:

- Automatically identify the summit or manually designate a different summit point.
- Calculate separate ascent and descent statistics, including distance, time, and pace.
- Calculate summit break time using an adjustable summit radius.

### 📊 Elevation Profile and GPS Data Table

- View an interactive elevation profile with zoom, pan, and point or segment selection.
- Display speed or steepness overlays with independently adjustable smoothing.
- Inspect individual GPS points in a detailed table, including coordinates, date, time, leg distance, leg time, speed, elevation, and compass bearing.
- Synchronize point and segment selections across the map, Elevation Plot, and GPS Data Table.

### ✏️ Track Editing and Processing Tools

- Drag individual GPS points on the map to correct their locations.
- Drag points vertically on the Elevation Plot to correct their elevations.
- Select, analyze, or delete individual points and contiguous track segments, with undo support for edits.
- Join multiple tracks into a new track while retaining the originals.
- Invert a track to reverse its direction. Original timestamps are retained, so timing-related statistics may no longer be appropriate.
- Reduce track points by minimum time interval, minimum distance, maximum point count, or automatic deviation using the Douglas-Peucker algorithm. Preview the resulting point count, distance, and elevation gain before applying changes.

### 📐 Elevation Smoothing and DEM Correction

- Choose from Moving Average, Savitzky-Golay, Gaussian, and Digital Elevation Model (DEM) correction methods.
- Adjust smoothing windows and elevation and moving-speed thresholds to control how statistics are calculated.
- Apply track-specific elevation smoothing settings without changing the defaults for other tracks.
- Replace recorded elevations for an entire track or selected points or segments with terrain elevations from the selected online DEM provider.

### 🧭 Create Waypoints and Routes

- Create standalone waypoints by entering coordinates or selecting locations on the map.
- Customize waypoint names, icons, and marker colors.
- Draw new routes by adding points directly on the map, with automatic DEM elevation retrieval.
- Save created routes as regular tracks for analysis, editing, comparison, and GPX export.

### 🗂️ Track Organization and Database Management

- Store tracks and waypoints in macOS database packages with the `.trackdb` extension, which Finder displays as a single document.
- Create and switch between multiple databases, or open a database directly from Finder.
- Convert older TrackAnalyzer database folders to the package format while preserving their contents.
- Search by track or waypoint name; sort by name, date, distance, time, elevation gain, or maximum elevation.
- Filter the sidebar by name, date, distance, time, elevation gain, waypoint name, or track appearance.
- Rename, duplicate, delete, and customize tracks and edit their recorded dates.
- Check the sidebar for errors, restore selected tracks, or rebuild database metrics and coordinate caches from stored GPX files.

### 🖨️ Comparison Reports and Printing

- Compare detailed statistics for two or more tracks side by side, with highest and lowest values highlighted where appropriate.
- Print landscape summaries of selected tracks, including name, date, distance, elapsed time, elevation gain, and maximum elevation.
- Print comparison reports or save either type of report as a PDF using the macOS print panel.

### 🖥️ Native macOS Application

TrackAnalyzer is designed specifically for macOS using Apple's native technologies to provide a clean, responsive interface, with a built-in offline User Guide.

---

## Installation

1. Download the latest **TrackAnalyzer.dmg** from the [**Releases** page](../../releases).
2. Open the downloaded DMG file.
3. Drag **TrackAnalyzer** into the **Applications** folder.
4. Launch TrackAnalyzer from your Applications folder.

The application is digitally signed with an Apple Developer ID and notarized by Apple.

---

## Requirements

- macOS 15 Sequoia or later
- Apple Silicon or Intel Mac

---

## Getting Started

1. Import a GPX, XML or GeoJSON file from your Mac or a compatible connected device.
2. Select a track in the sidebar or on the main map.
3. Open Track Statistics, Elevation Plot, or GPS Data Table to explore the track.
4. Use the editing and processing tools to refine the track or select multiple tracks for a Comparison Report.

For detailed instructions, open the built-in TrackAnalyzer User Guide from the application's Help menu.

**Data considerations:** GPX files with timestamps and elevation data provide the most complete analysis. Tracks without timestamps can still be analyzed for distance, shape, and elevation when available, but timing and speed statistics may be limited. Online DEM services require internet access, and modeled terrain elevations may differ from recorded GPS or barometric elevations.

---

## Screenshots

Main Map Window showing a selected track in Mountaineering Mode.
<img width="1398" height="874" alt="TrackAnalyzer main map in Mountaineering Mode" src="https://github.com/user-attachments/assets/f1eaa912-0e7d-48e6-ad7e-de9996fffed7" />

Elevation Plot showing a selected data point and smoothing curve.  Drag the point to change the elevation of that point.
<img width="1090" height="671" alt="TrackAnalyzer Elevation Plot with selected point and smoothing curve" src="https://github.com/user-attachments/assets/b3f98cc4-7dc8-4fa1-bf3a-0e5c2c2a8cc6" />

Click on a point on the Main Map and drag to change a location.
<img width="1354" height="815" alt="Editing a GPS track point on the TrackAnalyzer main map" src="https://github.com/user-attachments/assets/3a5fa1a9-d576-4f91-9ffc-42e97c312d24" />

---

## Current Status

TrackAnalyzer is under active development.

New features and improvements are added regularly based on testing and user feedback.

---

## Feedback

Bug reports and suggestions are always welcome.

If you discover a problem or have an idea for improving TrackAnalyzer, please open an Issue in this repository.

---

## Acknowledgements

TrackAnalyzer was designed and developed by Jerry Thomas with the assistance of OpenAI Codex and Anthropic Claude Code.

Codex and Claude Code contributed to software development, code optimization, debugging, documentation, and implementation of application features.

---

## License

Copyright © 2026 Jerry Thomas.

All rights reserved.

TrackAnalyzer is proprietary software. This repository is provided for distributing official releases of the application. Downloading the application does not grant permission to modify, redistribute, reverse engineer, or incorporate any portion of the software into other projects without the author's written permission.
