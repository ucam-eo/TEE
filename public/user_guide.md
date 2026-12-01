<!--
  SINGLE SOURCE OF TRUTH for the TEE user guide.
  Do not create derived copies (PDF/HTML content dumps). user_guide.html
  is only a renderer — it fetches and displays this file at runtime via
  marked.js, so edits here are reflected everywhere automatically.
-->
# TEE User Guide

> **Latest version:** This guide is also available on [GitHub](https://github.com/ucam-eo/TEE/blob/main/public/user_guide.md), which may be more up to date than the version bundled with the hosted server.

## What is TEE?

TEE (Tessera Embeddings Explorer) is a web-based tool for exploring and classifying land cover from satellite imagery. It uses **Tessera embeddings** — compact numerical summaries that capture what each 10m × 10m pixel of land "looks like" to a machine learning model trained on Sentinel-2 satellite data. Pixels with similar embeddings tend to be the same type of land cover (grassland, woodland, arable, urban, etc.), even if they are far apart geographically.

With TEE you can:

- **Explore** any 5km × 5km area on Earth, for any year from 2018 to 2025
- **Find similar pixels** instantly — double-click anywhere to highlight all similar locations across your area
- **Label habitats** using automatic clustering (with a settable seed, so a run is reproducible), manual pins, or polygon drawing — and export the result as classified-pixel polygons, not just points
- **Evaluate classifiers or regressors** on your own ground-truth data at any scale — from a single field to an entire country — with a learning curve or k-fold cross-validation, an honest spatial hold-out, and PNG/CSV export of every panel
- **Generate classification or regression maps** as GeoTIFFs for GIS, with an in-browser preview
- **Compare years** side by side to detect land-use change

> **Privacy by design:** Similarity searches and labelling run entirely in your browser — no data is sent to the server. ML evaluation runs on your own machine. Ground-truth shapefiles never leave your computer. The hosted server only serves map tiles and satellite imagery.

> **No account needed if you run it yourself.** [tee.cl.cam.ac.uk](https://tee.cl.cam.ac.uk) requires sign-in (or demo mode) because it's a shared server. If you [clone the repo](#option-a-all-local) and run TEE on your own machine instead (`./scripts/deploy-compute.sh --local`), there's no login, no account, and no third party involved at all — see [Compute Server Setup](#compute-server-setup).

## Contents

- [Quick Start](#quick-start)
- [The Viewport Manager](#the-viewport-manager)
- [The Viewer](#the-viewer) — modes, years, [exporting maps as GeoTIFF](#exporting-maps-geotiff)
- [Similarity Search](#similarity-search)
- [Labels](#labels) — exporting, sharing, importing
- [Classification Schemas](#classification-schemas) — UKHab, EUNIS, HOTW
- [Manual Labelling](#manual-labelling) — pins, polygons, similarity expansion
- [Auto-Labelling (K-Means Clustering)](#auto-labelling-k-means-clustering)
- [Compute Server Setup](#compute-server-setup) — deployment modes, GPU server, troubleshooting
- [Validation (Evaluating Classifiers)](#validation-evaluating-classifiers) — learning curves, k-fold cross-validation, confusion matrix, spatial splits, spatial k-fold, group by field, area-stratified split, train/test years, separate test file, task type, random seed, PNG/CSV export, worked examples (austria.zip, gothenburg.zip), Create Map + preview + projections, CLI
- [Postcard](#postcard) — a fun, no-account image generator
- [Data Privacy](#data-privacy)
- [Reference](#reference) — mouse controls, keyboard shortcuts, tips

---

## Quick Start

Opening TEE for the first time without an account shows a three-way
choice: **Sign in**, **Continue in demo mode** (browse existing viewports,
no account needed), or **Postcard** (see [Path 4](#path-4-just-want-a-fun-image)
below — no account, nothing saved, just a fun image). Once you have a
session (signed in, or demo mode already chosen), TEE goes straight to the
Viewport Manager from then on.

### Path 1: Explore a location

1. Open TEE — you'll see the **Viewport Manager** with a map (after the
   sign-in/demo/Postcard choice above, if this is your first visit)
2. Click **Create New Viewport**, search for a place (or click on the map), choose which years to process, and click **Create**
3. Processing takes a few minutes. When it finishes, click **Open**
4. **Double-click** any pixel on the map — TEE will instantly highlight every similar location in the area, coloured by how similar they are

### Path 2: Label habitats

1. Open a viewport, then switch to **Labelling** mode using the dropdown in the top-left header bar
2. In the bottom-right panel, click **Go** — TEE will automatically group the pixels into clusters of similar land cover
3. Review the clusters. Give meaningful names to the ones you want to keep (e.g., "Grassland", "Arable"), then click **Promote** to turn them into saved labels
4. Fine-tune by adding manual pins (Ctrl+click on the map) or drawing polygons (Ctrl+double-click to start drawing)
5. Click **Export** to save your labels as a Shapefile you can open in QGIS, or use as ground truth for validation

### Path 3: Evaluate classifiers

1. In the Viewport Manager, go to the **Validation** tab and click **Evaluate**
2. Drag and drop a ground-truth `.zip` shapefile (habitat survey polygons or points) onto the upload area
3. Choose a class field (the column in your shapefile that contains the habitat names), select a year, and tick the classifiers you want to test
4. Click **Run Evaluation** — TEE will train each classifier and show you learning curves and a confusion matrix so you can see how well the embeddings distinguish your habitat classes

> **Try it with a sample.** TEE ships two ground-truth datasets, so you can run a full evaluation without a shapefile of your own:
>
> - **Farmland: `austria.zip`** — Austrian INVEKOS crop fields (42,789 polygons, 17 crop classes). Many classes over a large area, and comparable with the TESSERA paper. [Download it](/sample-data/austria.zip), select field **"HabUK"**, year **2022**. See [Worked Example: austria.zip](#worked-example-austria-zip), including a spatial train/test split and how to compare your numbers against the paper.
> - **City: `gothenburg.zip`** (contributed by TEE users) — hand-drawn urban land cover in central Gothenburg (7,483 polygons, 5 classes). Small and quick to run. [Download it](/sample-data/gothenburg.zip), select field **"name"**, year **2024**. See [Worked Example: gothenburg.zip](#worked-example-gothenburg-zip).
>
> **Use 2022 for Austria, not a later year.** These labels are the 2022 INVEKOS declarations, and crops rotate every season — pairing them with a different year's embeddings asks the classifier to predict what was growing in a field two years earlier. It fails badly: weighted F1 drops from ~0.78 (2022) to ~0.30 (2024) on an otherwise identical run.
>
> Have a ground truth you could share? Contributions are welcome: open a pull request at https://github.com/ucam-eo/TEE.

### Path 4: Just want a fun image?

1. From the opening choice screen, click **Postcard** (or open `/postcard.html` directly, or use the 🌍 link in the Viewport Manager header)
2. Search for a place, or click the map to position the 10km × 6km frame
3. Click **Generate Postcard** and download the result

No account needed, and nothing is saved — see [Postcard](#postcard) below for
details.

---

## The Viewport Manager

The **Viewport Manager** is the home page you see when you open TEE. It has two main tabs (plus a Users tab for administrators):

| Tab | Purpose |
|-----|---------|
| **Viewports** | Create, manage, and open viewports |
| **Validation** | Evaluate classifiers on ground-truth shapefiles |
| **Users** | Create and manage user accounts (administrators and enrollers only) |

![Viewport Manager — tabs, viewport list, and map](images/viewport.png)

### Viewports Tab

A **viewport** is a 5km × 5km area of the Earth's surface for which TEE downloads and processes Sentinel-2 satellite embeddings. Think of it as a "study site" — you create one for each area you want to investigate.

The tab shows:

1. **Search** — type to filter your viewports by name
2. **Active viewport** — the viewport you currently have selected
3. **Create New Viewport** — search for a place name or paste coordinates (e.g., `52.2053, 0.1218`), then select which years to process. You can also click directly on the map to choose a location.
4. **Export / Import** — save all your viewports to a file, or restore them from a backup
5. **Viewport list** — grouped by who created them. Your own viewports show all actions (Open, +Year, Export, Delete); other people's viewports show only Open.

> **Note:** Only the person who created a viewport can delete it. Years without satellite coverage for your area are greyed out in the year selector. Check **Private** when creating a viewport to hide it from other users.

### Validation Tab

Click **Evaluate** to open the viewer in validation mode, where you can upload ground-truth shapefiles and test how well different classifiers can distinguish your habitat classes. You will need a compute server running first — see [Compute Server Setup](#compute-server-setup) below.

### Users Tab

Visible to administrators and enrollers. Here you can create new user accounts (with username, email, and password), set disk quotas, and enable or disable users.

---

## The Viewer

When you open a viewport, you enter the **Viewer** — a screen divided into six synchronized panels arranged in a 2×3 grid. All six panels show the same geographic area. When you pan or zoom in one panel, all the others follow.

![Viewer in Explore mode — 6-panel synchronized grid](images/explore.png)

The header bar at the top lets you switch between different **modes**, each of which shows different information in the six panels:

![The header bar: mode dropdown, help, feedback, and similarity slider](images/ui_header_bar.png)

### Panel Layout by Mode

Each mode rearranges the six panels. Panels in the same position always show the same geographic area. Blue-highlighted panels change between modes:

![Panel layout by mode — 2×3 grid for Explore, Change Detection, Labelling, and Validation](images/panel_layout.png)

**What are the embedding colour panels?** Each pixel's 128-dimensional embedding is compressed down to 3 numbers and displayed as a colour (red, green, blue). Pixels with similar colours have similar embeddings, which usually means similar land cover. This gives you a quick visual overview of the landscape structure.

**What is dimensionality reduction?** Panel 4 shows PCA or UMAP — two different ways to visualise high-dimensional data in 2D. Each dot represents one pixel, and pixels that are close together in this view have similar embeddings. Clusters of dots often correspond to distinct land cover types.

### Switching Modes

TEE has four modes: **Explore**, **Change Detection**, **Labelling**, and **Validation**. Use the **layout dropdown** in the top-left of the header bar to switch between Explore, Change Detection, and Labelling — these three all work on the viewport you currently have loaded, so you can freely switch between them.

**Validation** mode is different: it has no loaded viewport at all (you upload your own ground-truth shapefile and evaluate directly against live embeddings — see [Validation](#validation-evaluating-classifiers) below), so it isn't one of the dropdown's choices. Enter it from the Viewport Manager's **Validation** tab's **Evaluate** button; the layout dropdown is greyed out for the duration, since none of Explore/Change Detection/Labelling have a viewport to work with while you're there. Use **← Back** to leave Validation mode and return to the Viewport Manager.

### Switching Years

Use the **year dropdown** above the embedding panels to change which year's satellite data you're viewing. In Change Detection mode, Year 1 and Year 2 can be set independently to compare any two years.

### Exporting Maps (GeoTIFF)

You can download the embedding maps, the change heatmap and the Labelling classification map as GeoTIFF files, to make your own maps in QGIS, ArcGIS or similar instead of taking screenshots. Every export covers the **whole viewport** (not just the part on screen), at the full 10 m resolution, and is georeferenced in WGS 84 (EPSG:4326), so the files line up with each other and with any other GIS layer.

**Embedding maps** (Explore and Change Detection modes)

1. Pick the year in the panel's **year dropdown**.
2. Click **⤓ GeoTIFF** in the **Tessera Embeddings** panel header. In Change Detection mode, each of the two embedding panels has its own button, for its own year.
3. You get `<viewport>_<year>_embeddings.tif`: an RGB image of that year's embeddings, coloured as on screen.

**Change heatmap** (Change Detection mode)

1. Set two **different** years in the two embedding panels and wait for the Change Heatmap to appear. A viewport with only one year shows *"Add another year for this location"*: use **+ Year** next to the viewport in the Viewport Manager, then come back.
2. Open the **⤓ GeoTIFF** menu in the **Change Heatmap** panel header and choose:
   - **Map image (as shown)**: a ready-made picture, coloured as on screen (purple = little change, yellow = most change). Pixels with no data in either year are transparent. Best for dropping straight into a report or map layout.
   - **Change values (for GIS analysis)**: the amount of change at each pixel as a number (the distance between the two years' embeddings; 0 = no change, larger = more change). Pixels with no data are marked as no-data. Best when you want your own colours, a threshold such as "only pixels above X", or statistics.
3. You get `<viewport>_<year1>-<year2>_change_heatmap.tif` or `..._change_distance.tif`.

**Classification map** (Labelling mode, manual labels)

1. Classify pixels as usual: draw polygons, and/or set a similarity threshold on your classes, until the map in the labelling panel looks right.
2. Open **Export** in the labelling panel and choose **Map (GeoTIFF)**.
3. You get `<viewport>_<year>_classification.tif`: exactly the pixels shown in TEE (no re-rasterising of the vector exports needed). It has one band of class numbers, 0 = unclassified (marked as no-data, so transparent) and 1, 2, … = your classes, with the class colours built in. The class names, codes and colours are listed in the file's metadata as `class_1`, `class_2`, ….

**Opening the files in QGIS:** drag the `.tif` into the Layers panel. The embedding map, the coloured heatmap and the classification map display as they look in TEE (the classification at full opacity; set the layer's opacity in QGIS if you want it see-through). QGIS labels the classification's legend by class number; rename the entries under *Symbology* using the `class_N` names in the metadata. For the change values, open *Layer Properties → Symbology*, choose *Singleband pseudocolor* and a colour ramp (e.g. Viridis), and set the min/max to taste. The on-screen heatmap tops out at 1.5× the median change, which is a good starting maximum. Each file's metadata (*Layer Properties → Information*) records the viewport, the year(s) and, for the coloured heatmap, the colour scale used.

### Satellite Imagery Source

Use the **satellite source dropdown** in Panel 2 to switch between different imagery providers (Esri World Imagery, Google). The acquisition date of the currently displayed imagery is shown below the dropdown when available — this is useful for understanding what the satellite saw on a specific date.

---

## Similarity Search

This is TEE's core exploration feature, available in **Explore** mode. **Double-click** anywhere on any panel to find every pixel in the viewport that looks similar to the one you clicked. TEE compares the clicked pixel's embedding to all other pixels and highlights the matches — all within your browser, with no data sent to any server.

| Step | What to do |
|------|------------|
| 1 | **Double-click** any pixel on the map |
| 2 | Coloured dots appear across all panels showing similar locations. Adjust the **similarity slider** in the header bar — drag left for stricter matching (fewer, more similar results), drag right for looser matching (more results, less similar). |

![Similarity slider in the header bar](images/ui_similarity_slider.png)

This is a quick way to explore what the embeddings "see" at any location. For building up a full set of habitat labels, see [Auto-Labelling](#auto-labelling-k-means-clustering) (which groups pixels into clusters you can review and promote) and [Manual Labelling](#manual-labelling) (which lets you place individual pins and draw polygons).

> **First search takes a moment:** The first time you search in a viewport, TEE downloads the embedding data for all pixels (~20–50MB) and caches it in your browser. After that, all searches are instant.

**Single click** (without double-clicking) places a crosshair marker across all panels — useful for cross-referencing a location between the satellite view, the map, and the embedding panels without triggering a full similarity search.

---

## Labels

A **label** is a named group of pixels that you've identified as belonging to the same land cover type (e.g., "Grassland", "Woodland", "Arable"). Labels are the building blocks for both manual habitat mapping and machine-learning evaluation.

![Labelling toolbar: Schema, Export, Import, Share](images/ui_labelling_toolbar.png)

There are three ways to create labels:
- **Auto-labelling** — run K-means clustering, then promote the clusters you want (see [Auto-Labelling](#auto-labelling-k-means-clustering))
- **Manual pins and polygons** — place individual points or draw areas on the map (see [Manual Labelling](#manual-labelling))
- **Import** — load labels from a previously exported JSON, CSV, or Shapefile

Once you have labels, you can:

| What you can do | How |
|-----------------|-----|
| **Show or hide** a label on the map | Click the eye icon next to the label name |
| **Delete** a label | Click the **trash** icon or **×** next to it |
| **See coverage across years** | Click the **clock icon** next to a label — it shows how many similar pixels exist in each year |
| **Import** labels from a file | Click **Import** and select a JSON, GeoJSON, CSV, or ESRI Shapefile (.zip) |
| **Export** labels | Click **Export** — see formats below |

Labels are saved in your browser's local storage, so they persist across page reloads and are tied to the viewport name. However, **local storage is volatile** — it can be cleared by browser updates, clearing browsing data, or switching browsers. Always save your work by exporting regularly. The **Export** button turns red when you have unsaved changes as a reminder.

### Exporting Labels

The **Export** button and its menu live in the Labelling-mode header bar, and it's the same menu whether you're on the Auto-label or the Manual Label sub-tab — all seven formats are always available and all of them export every label you currently have (auto-promoted clusters, similarity-search labels, manual pins, and polygons alike):

| Format | What it's for |
|--------|---------------|
| **JSON (full)** | Re-import into TEE later — includes the embeddings, the embedding year, the Tessera dataset version (e.g. "1.0"), and all per-label metadata |
| **GeoJSON** | Open in QGIS or other GIS tools — points for pins, polygon outlines for everything with pixels |
| **ESRI Shapefile (ZIP)** | Standard GIS interchange format — opens in QGIS, ArcGIS, etc. Can also be used as ground truth for validation. |
| **CSV (points)** | A summary: one row per label — `name, code, type, lat, lon, pixel_count` — at the label's representative location (the pin itself for a pin, the vertex centroid for a polygon, a representative pixel for a cluster or similarity label). The quickest path into Google Earth Engine (`ee.FeatureCollection` from a lat/lon CSV) or ArcGIS's **Add XY Data**, or just a spreadsheet. It is **not** the full pixel set — use GeoJSON, Shapefile, or KML for that. |
| **KML** | One Placemark per label, coloured to match its label colour — opens directly in Google Earth; ArcGIS and Google Earth Engine can import KML too |
| **Map (GeoTIFF)** | The classification map from the Manual Label tab, pixel for pixel as shown in TEE, as a georeferenced raster for QGIS / ArcGIS: class numbers (0 = unclassified) with the class colours built in. See [Exporting Maps (GeoTIFF)](#exporting-maps-geotiff). |
| **Map (JPG)** | A screenshot of the current satellite view with label overlays and a legend — good for presentations. It fetches full-resolution satellite tiles for the visible area, so it can take a few seconds; while it runs, the **Export** button shows progress with a ✕ — click it to cancel. |

> **How export works:** For pixel labels (auto-labelling or similarity search), TEE converts the raster (grid of coloured pixels) to vector polygons (outlines) for the GeoJSON, Shapefile, and KML formats. This keeps files compact — a label covering 50,000 pixels becomes a few polygon shapes rather than 50,000 points — and import converts the polygons back to pixels. CSV is the exception noted above: one representative point per label, never the full shape.
>
> **Classified pixels (not points):** the export menu has a checkbox with this label. Tick it and the vector formats (GeoJSON / Shapefile / KML) export the **full manual-labelling classification** — every viewport pixel assigned to a class by polygon interiors and threshold-gated nearest-centroid, vectorised into one polygon set per class, exactly as a promoted auto-label cluster would be. This is what to use to turn a manual-labelling result into a map figure. It needs a **similarity threshold** set on your classes (otherwise only hand-drawn polygon interiors are classified); if nothing is classified, the export falls back to the placed labels. The classification matches the Panel 5 overlay you see on screen.
>
> **CSV import** expects a header row with latitude/longitude columns (`lat`/`lon`, `latitude`/`longitude`, or `x`/`y`) and, optionally, `name` and `code` columns. Multiple rows sharing the same name are grouped back into a single label, the same way GeoJSON import works. KML is export-only — TEE cannot import KML files back in.

### Sharing Labels

You can share your labels with other TEE users via the **Share** button in the header bar. There are two options:

| Mode | What gets shared | Who can see it |
|------|-----------------|---------------|
| **Private** | Embedding vectors only (no geographic coordinates) | Nobody else — this contributes anonymised data to Tessera's global habitat model |
| **Public** | Full ESRI Shapefile including locations | Other users viewing the same viewport on the same server |

Check **Hide label locations** when sharing publicly to strip geographic coordinates from the export — this shares class names and embeddings but not where on Earth they are.

### Importing Shared Labels

Click **Import** → **Shared Labels** to see labels that other users have shared on the same viewport. A notification badge appears on the Import button when new shared labels are available. Click any shared label set to add it to your workspace.

---

## Classification Schemas

When labelling habitats (either manually or via auto-labelling), you can use a standard habitat classification scheme rather than inventing label names and colours from scratch. Click **Schema** in the header bar to open the schema browser — a draggable floating window with a search box.

![Schema dropdown showing the three built-in schemas and the Custom upload option](images/ui_schema_menu.png)

TEE includes three built-in schemas:

| Schema | Description |
|--------|-------------|
| **UKHab v2** | UK Habitat Classification v2.01 — the standard for UK habitat surveys (e.g., "g1a Lowland dry acid grassland", "w1f Lowland mixed deciduous woodland") |
| **EUNIS** | European Nature Information System — a pan-European classification with 6 top-level groups and ~280 habitat types |
| **Habitats of the World (HOTW)** | A global scheme organised by continental guides |

You can also upload a **custom schema** if your project uses a different classification. Choose **Custom** in the schema browser and select your file. A ready-to-edit starting point is bundled with the app: download [`custom-schema-template.json`](/schemas/custom-schema-template.json) (or the tab-indented [`custom-schema-template.txt`](/schemas/custom-schema-template.txt)), replace the placeholder codes and names with your own, then upload it. The format is documented in [`docs/examples/`](https://github.com/ucam-eo/TEE/blob/main/docs/examples/README.md).

To use a schema: open the browser, type to filter (e.g., "grassland"), and click an entry. TEE sets it as the active label with the standard code, name, and colour. This ensures consistent naming across your team and makes labels directly comparable with other datasets using the same scheme.

---

## Manual Labelling

Manual labelling lets you build habitat classes by hand — placing individual pins, drawing polygons around areas, or expanding from a seed point using similarity search. This is useful when automatic clustering doesn't capture the classes you need, or when you have specific expert knowledge about what's on the ground.

### Getting Started

1. Switch to **Labelling** mode using the layout dropdown in the header bar
2. In Panel 6 (bottom-right), select **Manual Label** from the sub-mode dropdown
3. Set an active label — either type a name and pick a colour manually, or select one from a [classification schema](#classification-schemas)
4. Click **Set**. The button briefly confirms with "✓ Ready" and the "Active:" row flashes — the label won't appear in the Manual Labels list until you actually place a pin or polygon for it, so this confirmation is how you know the name and colour are staged

### Placing Labels

| Method | How | Best for |
|--------|-----|----------|
| **Pin** | Hold Ctrl and click on the map (Cmd+click on Mac) | Identifying specific locations — a single field, a patch of woodland |
| **Polygon** | Hold Ctrl and double-click to start drawing, then click to add corners, and close the shape | Drawing around a large area of known habitat |
| **Similarity slider** | After placing a pin or polygon, drag the similarity slider on the label entry to expand coverage. Use the **−/+** buttons to step by one, or click the number itself to type an exact threshold. | Finding more of the same habitat type beyond the area you drew |

The per-class slider responds instantly once you've placed the first pin or polygon for a class — the per-pixel search is computed once and cached, so dragging (or stepping with −/+) only re-thresholds that cached result rather than re-scanning the whole viewport. The very first drag after adding or removing label points still recomputes.

### Polygon Search Mode

When you draw a polygon, TEE needs to decide how to represent the land cover inside it as a single "signature" for similarity search. There are two options, selectable before you start drawing:

- **Mean** (default) — averages all the pixel embeddings inside the polygon into one representative value. Works well when the polygon contains a single, fairly uniform habitat type.
- **Union** — keeps every individual pixel embedding separately. Better when the polygon contains a mix of sub-types (e.g., a field with both long and short grass) and you want to find all of them.

### Classification Overlay

Once you have two or more label classes defined, click **Classify** in Panel 5 to generate a full-viewport classification. TEE assigns every pixel to whichever label class it most closely resembles based on embedding distance (polygon interiors first, then threshold-gated nearest-centroid for the rest). This gives you a quick preview of what a habitat map based on your labels would look like.

To take this classification out of TEE, tick **Classified pixels (not points)** in the label export menu before exporting to GeoJSON / Shapefile / KML — see [Exporting Labels](#exporting-labels). It needs a similarity threshold set on your classes.

---

## Auto-Labelling (K-Means Clustering)

![Labelling mode — K-means clusters promoted to labels, classification overlay](images/labelling.png)

Instead of labelling every habitat type by hand, you can ask TEE to automatically group the pixels in your viewport into clusters of similar land cover. This uses an algorithm called **K-means**, which divides all the pixels into a set number of groups (you choose how many) based on how similar their embeddings are.

Panel 6 hosts the auto-labelling UI — a dropdown at the top switches between **Auto-label** (clusters) and **Manual Label** (pins, polygons), with the cluster list on the left and the saved label list on the right:

![Panel 6 in labelling mode: Auto-label sub-mode, cluster list, and label list](images/ui_panel6_labelling.png)

The clusters are **temporary previews** — you review them, name the ones that correspond to real habitat types, and "promote" them to saved labels. Clusters you don't want can simply be ignored.

Once a cluster is promoted, its row in the **Labels** column gets a few small icons:

| Icon | Meaning |
|------|---------|
| ◎ | Set this as the **active label** |
| 🕓 | Show a **coverage timeline** for this label across all available years |
| 🗑️ | **Delete** the label |
| 👁 (below the row) | **Toggle visibility** on the map — greys out to 🙈 when hidden |

![Auto-label controls: k, seed and method, then click Go](images/ui_seg_controls.png)

| Step | What to do |
|------|------------|
| 1 | In Panel 6, set **k** (the number of clusters) using the slider — start with 5–10 |
| 2 | Optionally set the **seed** (default 42) and the **method** (default k-means) — see below |
| 3 | Click **Go** — TEE runs the clustering and colours each cluster on the map |
| 4 | Review the cluster list: each entry shows a colour swatch, pixel count, and percentage of the viewport |
| 5 | Name the clusters you want to keep, then click the **Promote** arrow (↗) next to each one. Or click **Promote All** to promote everything at once. |

> **Tip:** If two clusters represent the same habitat type, give them the same name before promoting — they will be merged into a single label automatically.

### The clustering seed

K-means starts from a random pick of initial cluster centres (K-means++) and, on a large viewport, runs on a random subsample of the pixels — so two runs with the same **k** could previously land on slightly different clusters. The **seed** box (default **42**) fixes both of those random draws: **the same seed + the same k + the same year's embeddings gives you the same clusters every time.** Change the seed if you want to try a different partition of the same data — for example when a cluster mixes two habitat types and you want to see whether another starting point separates them.

### The clustering method

The dropdown next to the seed chooses how the clusters are computed. **k-means** (the default) is the clustering described above and gives exactly the same clusters as before. The other three take longer but depend much less on the seed:

| Method | What it does |
|--------|--------------|
| **k-means** | One K-means run on a sample of the pixels. Fastest. |
| **Stable** | K-means with 32 clusters, then the two most similar clusters are merged (Ward's criterion) again and again until *k* are left, and the *k* centres are refined. |
| **Stable + smooth** | *Stable*, then each pixel may switch to the cluster that most of its 8 neighbours belong to, unless its own embedding clearly says otherwise (a Markov random field). Removes isolated pixels inside fields. |
| **Stable + Gaussian** | Blurs the embeddings over about 10 m, then runs *Stable*. An alternative to smoothing. |

On a viewport whose source data has gaps (pixels without an embedding), both smoothing methods use only the pixels that have data: a pixel next to a gap is judged by its remaining neighbours, and the blur averages over the pixels with data only. If the smoothing cannot run at all, the cluster list says so and shows the clusters of *Stable*.

Measured on a 5 × 5 km Gothenburg viewport (k = 5, seeds 1–100): with k-means, 21.6 % of the pixels change cluster between two seeds, with *Stable* 1.8 %. On an Austrian crop tile (k = 17, 20 seeds), *Stable + smooth* lowers the share of neighbouring pixels inside one field that fall into different clusters from 22.6 % to 13.0 %. On that viewport a run takes about 0.8–1.1 s in Chrome (k = 5–17) instead of 0.3–0.7 s.

### Suggested Workflow

This workflow combines automatic clustering with manual refinement to build a good set of habitat labels efficiently:

![Suggested labelling workflow](images/workflow.png)

---

## Compute Server Setup

Before you can use the validation features (evaluating classifiers, creating maps), you need a **compute server** running. This is a separate process called `tee-compute` that handles all the machine-learning work. It can run on your own laptop, or on a remote server with a GPU for faster processing.

The hosted TEE website only serves map tiles and satellite imagery — it does not run any machine learning. This design keeps your ground-truth data private.

### How It Works

![Architecture — tee.cl.cam.ac.uk runs the Django back end (in a Docker container) plus a separate VQ bolt-on service, both reading from the cloud embedding repository; the back end serves the front end (TEE-UI and the label store) in your browser, and the front end talks to your own compute server (Flask, GeoTessera, and tee-evaluate), which also reads embeddings from the cloud embedding repository](images/architecture.png)

### Deployment Modes

There are several ways to run the compute server, depending on your situation:

| Mode | Setup guide | What you run | UI comes from | ML runs on | Best for |
|------|:-----------:|-------------|--------------|-----------|----------|
| **Hosted only** | — | Nothing — just use the website | tee.cl.cam.ac.uk | No ML available | Exploring and labelling (no evaluation) |
| **All local** | [Option A](#option-a-all-local) | Django + tee-compute on laptop | Your laptop | Your laptop | Trying it out — no GPU, no SSH, no server |
| **Remote GPU** | [Option B](#option-b-remote-gpu-server) | SSH tunnel to a GPU server | tee.cl.cam.ac.uk (proxied) | GPU server | Large datasets, fast training |
| **Local + GPU** | [Option C](#option-c-local-ui-remote-gpu) | Django on laptop + SSH tunnel | Your laptop | GPU server | Local viewports + GPU evaluation |

| What the component does | Hosted server | Your compute server |
|------------------------|:------------:|:------------------:|
| Map tiles and satellite imagery | ✓ | |
| Embedding tile visualisations | ✓ | |
| Label sharing between users | ✓ | |
| Viewport creation and management | ✓ | |
| Shapefile upload and processing | | ✓ |
| Embedding data sampling | | ✓ |
| Classifier training and evaluation | | ✓ |
| Trained model download | | ✓ |

### Which Option Do You Need?

- **Just want to try evaluation — no GPU, no SSH, no server?** Use **Option A: All Local**, below. You do not need an SSH key, a remote machine, or a "server administrator" for this — skip straight past Option B, none of it applies to you.
- **Have SSH access to a machine with a GPU** (your own server, a lab machine, a cloud VM you've set up) and want faster training? Use **Option B: Remote GPU Server**.
- **Want the hosted website's UI, but GPU evaluation?** Use **Option C: Local UI, Remote GPU** — a light combination of A and B.

### Option A: All Local

Everything — the web interface and the compute server — runs on your own
laptop. Nothing to configure, no SSH keys, no account, no third party
involved.

**Step 1: Get the code and set up Python** (one-time)

```bash
git clone https://github.com/ucam-eo/TEE.git
cd TEE
python3 -m venv venv
venv/bin/pip install -r requirements.txt
```

This downloads TEE's source code and installs everything it needs into a
local Python environment (`venv/`) inside the folder you just cloned. It
can take a few minutes the first time. If you've never used a terminal
before, see [How to open a terminal](https://tutorials.codebar.io/command-line/introduction/tutorial.html)
for a beginner-friendly guide.

**Step 2: Start it**

Run this from inside the `TEE` folder you just created:

```bash
./scripts/deploy-compute.sh --local
```

**What success looks like** — you should see:

```
=== Starting Django on localhost:8001 ===
  Django OK (PID: 12345)
  Starting tee-compute on localhost:8002
  tee-compute OK (PID: 12346)

    Open http://localhost:8001
```

Then open **http://localhost:8001** and go to **Validation > Evaluate**.

**If you see `Django FAILED` or `tee-compute FAILED`** instead, the script
names a log file to check (e.g. `logs/compute_server.log`, inside your
`TEE` folder) — open it and look at the last few lines for the actual
error. The most common causes:

| What the log shows | What it means | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named '...'` | Step 1's `pip install` didn't finish, or you ran the script from a different terminal/folder than where you created `venv/` | Re-run `venv/bin/pip install -r requirements.txt` from inside the `TEE` folder, then retry |
| `Address already in use` | Something else is already using port 8001 or 8002 (maybe an earlier attempt still running) | Run `./shutdown.sh` first, then try again |
| Nothing printed, script exits immediately | You ran it from outside the `TEE` folder | `cd` into the `TEE` folder you cloned in Step 1, then re-run |
| `Migration FAILED`, or the page loads but shows `OperationalError: no such table: auth_user` | The database hasn't been set up yet — this happens on a brand-new checkout, or an older checkout from before this step was automated | Run `venv/bin/python manage.py migrate` from inside the `TEE` folder, then retry. If you're on an older checkout, `git pull` first to get the version of `deploy-compute.sh` that does this automatically. |
| `unknown option --` followed by an `ssh` usage message, and the page won't load | A typo in the flag (e.g. `--local.` with a stray period, or any misspelled `--` option) was silently read as a remote server name instead of being rejected | Double-check the command matches exactly: `./scripts/deploy-compute.sh --local` (no trailing punctuation). On an older checkout, `git pull` first — newer versions reject unrecognized `--` flags with a clear error instead of passing them to `ssh`. |

### Option B: Remote GPU Server

Use this if you have SSH access to a machine with a GPU you want training
to run on — your own server, a lab machine, a cloud VM, anything you can
`ssh` into. **"The server administrator" below just means whoever
controls SSH access to *that specific machine*** — if it's your own cloud
VM, that's you; otherwise it's whoever manages accounts on it (IT support,
a lab manager, etc.). It is not a fixed TEE project contact — TEE doesn't
provide or manage GPU servers for you.

**Step 0: Open a terminal on your laptop**

- **Mac**: press Cmd+Space, type "Terminal", press Enter
- **Windows**: press Win+X, select "Windows PowerShell", or install [Windows Terminal](https://learn.microsoft.com/en-us/windows/terminal/install)

**Step 1: Get SSH access to the server**

SSH is how your laptop connects securely to the remote server. First, check if you already have an SSH key:
```bash
cat ~/.ssh/id_rsa.pub
```
If you see "No such file", generate one (you'll be asked for a passphrase — choose something memorable, or press Enter to skip):
```bash
ssh-keygen
```
Then print your public key:
```bash
cat ~/.ssh/id_rsa.pub
```
Send that output to whoever controls the server (see note above), and ask
them to add it to `~/.ssh/authorized_keys` on that machine so you can log
in without a password. If it's your own machine, add it yourself.

**Step 2: Configure SSH for easy access**

Add the server to your SSH config file (`~/.ssh/config`) so you can refer to it by a short nickname instead of typing the full address every time:
```
Host gpu-box
    HostName myhost.uk       # replace with your server's address
    User yourname            # replace with your username on the server
    ControlMaster auto
    ControlPath ~/.ssh/ctrl-%r@%h:%p
    ControlPersist 10m
```

The `Control*` lines are optional but helpful — they mean you only need to enter your password once, and subsequent connections reuse it for 10 minutes.

**Step 3: Test the connection**
```bash
ssh gpu-box    # should log in without asking for a password
```

**Step 4: Set up the code on the server**
```bash
ssh gpu-box
git clone https://github.com/ucam-eo/TEE.git ~/TEE
python3 -m venv ~/TEE/venv
exit
```

**Step 5: Deploy and start**

Run the deploy script from your laptop (not over SSH — from your own
terminal). It connects to the server, pulls the latest code, installs
dependencies, and starts the compute server with an SSH tunnel back to
your laptop:

```bash
./scripts/deploy-compute.sh gpu-box
```

Then open **http://localhost:8001** in your browser.

> **Why localhost?** Web browsers block mixed HTTP/HTTPS requests for security. The deploy script creates a local proxy on your laptop that serves the TEE interface over plain HTTP, so evaluation requests can reach the compute server without being blocked.

> **PyTorch note:** If you want to use the U-Net or Deep MLP (BatchNorm) classifiers, add `--install-torch` to the deploy command the first time, e.g. `./scripts/deploy-compute.sh --install-torch gpu-box`. The script auto-detects your GPU's CUDA version. Deep MLP runs fine on CPU; U-Net benefits greatly from a GPU. If it installs the wrong CUDA version, see [Fixing PyTorch CUDA version mismatch](#fixing-pytorch-cuda-version-mismatch) at the end of this section.

### Option C: Local UI, Remote GPU

Complete Option B's one-time server setup first (Steps 0–4), then run:

```bash
./scripts/deploy-compute.sh --local gpu-box
```

This starts Django on your laptop (so viewport creation and labelling
work locally) while evaluation runs on the remote GPU machine over an SSH
tunnel — the "Local + GPU" row in the table above.

---

### Deploy Commands Reference

All modes use a single script: `./scripts/deploy-compute.sh`

| Command | Mode | When to use |
|---------|------|-------------|
| `deploy-compute.sh --local` | All local (Option A) | No GPU, no SSH — try it out |
| `deploy-compute.sh gpu-box` | Remote GPU (Option B) | GPU evaluation, UI proxied from tee.cl |
| `deploy-compute.sh --local gpu-box` | Local UI + GPU (Option C) | Local viewports/labelling + GPU evaluation |
| `deploy-compute.sh gpu-box --no-tunnel` | Deploy only | Update code on server without starting evaluation |

In all cases, open **http://localhost:8001** in your browser after running the command.

---

### Troubleshooting

| Problem | What to do |
|---------|------------|
| `Connection refused` | The compute server isn't running. Re-run the deploy script. |
| `Cannot reach hosted server` | Check your internet connection: `curl https://tee.cl.cam.ac.uk/health` |
| `No GeoTessera tiles found` | Evaluations use the v1.1 embeddings, which cover the whole land surface for 2017–2025, so this usually means the area is over the sea or outside 2017–2025. A few areas were left out of individual years for lack of satellite observations; try a neighbouring year. |
| `ModuleNotFoundError` (All Local) | Dependencies aren't installed, or you're not running from inside the `TEE` folder. From inside it: `venv/bin/pip install -r requirements.txt` |
| `ModuleNotFoundError` (Remote GPU) | Dependencies aren't installed on the server. Run: `ssh gpu-box '~/TEE/venv/bin/pip install -r ~/TEE/requirements.txt'` |
| Script exits immediately with no output | You ran `deploy-compute.sh` from outside the `TEE` folder — `cd` into it first |
| SSH keeps disconnecting | Add `-o ServerAliveInterval=60` to your SSH config to send keep-alive signals. |
| `Address already in use` on the server | Another process is using the port. Try a different one: `ssh -L 8001:localhost:5050 gpu-box '~/TEE/venv/bin/tee-compute --port 5050'` |
| `Could not resolve hostname gpu-box` | Make sure you've added the server to your `~/.ssh/config` file (Step 2 above). |
| SSH asks for passphrase every time | Run `ssh-add` once to cache your key for the session. |
| Evaluation takes several minutes to start | The first run for each shapefile downloads embedding tiles from GeoTessera. This is normal for large areas (e.g., country-scale). The data is cached, so the next run with the same shapefile, field, and year will start much faster. |
| `Skipping U-Net: PyTorch not installed` / `Failed to train deep_mlp: ... requires PyTorch` | Install PyTorch with `--install-torch` flag. |
| U-Net runs but doesn't use the GPU | CUDA version mismatch — see below. |

> **Tip:** Click the **Status** button in the viewer header bar to see which machines are running the backend and compute server.

#### Fixing PyTorch CUDA version mismatch

If U-Net ignores the GPU and falls back to CPU, the installed PyTorch may have been built for a different CUDA version than your GPU driver supports. To check:

```bash
# On the GPU server (ssh gpu-box first):

# 1. Check your driver's CUDA version (top-right corner of the output)
nvidia-smi

# 2. Check if PyTorch can see the GPU
~/TEE/venv/bin/python3 -c "import torch; print(torch.cuda.is_available())"
```

If `nvidia-smi` shows a GPU but `torch.cuda.is_available()` returns False, install the correct PyTorch version:

```bash
# Example: your driver reports CUDA 12.2 → install PyTorch for CUDA 12.1
~/TEE/venv/bin/pip install torch==2.5.1+cu121 --index-url https://download.pytorch.org/whl/cu121
```

| Your driver's CUDA version | PyTorch install URL |
|----------------------------|---------------------|
| 11.8 or newer | `https://download.pytorch.org/whl/cu118` |
| 12.1 or newer | `https://download.pytorch.org/whl/cu121` |
| No GPU / CPU only | `https://download.pytorch.org/whl/cpu` |

---

## Validation (Evaluating Classifiers)

Validation answers the question: **"How well can machine learning distinguish my habitat classes using satellite embeddings?"** You upload a ground-truth shapefile (polygons or points with habitat labels from a field survey, for example), and TEE trains several classifiers on increasing amounts of your data. The result is a **learning curve** showing how accuracy improves as more training data is added, plus a **confusion matrix** showing which classes get mixed up.

![Validation — learning curves, confusion matrix, and ground truth overlay](images/validation.png)

> All evaluation runs on your **compute server**, not on the hosted TEE website. Your ground-truth data stays on your machine. See [Compute Server Setup](#compute-server-setup) above if you haven't set this up yet.

> **A caution on comparing scores: the evaluation protocol can move a score as much as the
> model does.** Several settings below aren't just tuning knobs — changing one, with the
> exact same data and the exact same classifier, can shift the reported F1/R² by as much as
> switching to a genuinely better or worse model would. On a real 17-class run we measured:
> **Macro vs Weighted F1** (same predictions, different aggregation) — a difference of over
> 0.2; **[Sampling Strategy](#sampling-strategy)** (sqrt-proportional vs equal) — up to 0.1;
> **[Group by Field](#group-by-field-avoiding-within-field-leakage)** (removing pixel-level
> leakage) — up to 0.06, usually downward. None of these is a bug, and none is "more
> correct" in the abstract — macro and weighted F1 answer different questions, and a
> leakage-free split is the more honest number even though it's lower. The practical
> takeaway: **don't compare two F1 numbers unless you know both used the same metric,
> sampling strategy, and split settings** — a score that looks worse after you change a
> setting usually just got more honest, not more wrong, and a score that looks better after
> changing a setting isn't necessarily a better model.

### Step-by-Step

| Step | Panel | What to do |
|------|-------|------------|
| 1 | — | In the Viewport Manager, go to the **Validation** tab and click **Evaluate** |
| 2 | 1 | Drag and drop one or more `.zip` shapefiles onto the upload area. Polygons, points, or a mix all work. Uploads **accumulate** (the features are merged) — the panel lists what's currently loaded, with feature counts; click **Clear** to start over. |

> **Point ground truth:** each point is treated as one labelled 10 m pixel. TEE uses the points themselves rather than sampling inside them (a random subset if there are more than **Max pixel samples**), and for the area-based **Sampling** strategies each point counts as one pixel's area. Points appear as small red circles on the map. Spatial MLP and U-Net need labelled pixels inside each 256×256 patch, so sparse points give them much less to learn from than polygons do.
| 3 | 2 | Check the satellite panel — your polygons should appear as red outlines on the map |
| 4 | 3 | Review the class table — it shows each habitat class and how many polygons/pixels it contains |
| 5 | 1 | Select the **Class field** (the column in your shapefile with habitat names or numeric targets). Optionally set **Task type** if the auto-detection is wrong (see [Task Type](#task-type-classification-vs-regression)), and pick the **Year of training** / **Year of test** satellite data (see [Train/Test Years](#train-test-years-optional) — leave both the same for a standard single-year run). *(Optional)* drop a repeat-survey shapefile in **Test Ground Truth** to use it as the held-out test set (see [Separate Test File](#separate-test-file-optional)) |
| 6 | 1 | Tick the **Classifiers** you want to test. Click the **...** button next to each one to see and adjust its parameters. Click **+** to add a variant with different settings (see [Hyperparameter Variants](#hyperparameter-variants)). |
| 7 | 1 | Adjust **Max pixel samples**, **Sampling** strategy, **Max patches** (for spatial classifiers), the **Evaluation method** — learning curve or k-fold CV (see [Evaluation Method](#evaluation-method-learning-curve-or-k-fold)) — and the **Random seed** (see [Reproducibility](#reproducibility-the-random-seed)) |
| 8 | 1 | *(Optional)* Set up a **Spatial split** — draw separate train and test regions on the map to avoid spatial autocorrelation (see [Spatial Train/Test Split](#spatial-train-test-split-optional)) |
| 9 | 1 | *(Optional)* Click **Generate Config** to save your current settings as a JSON file for later, or **Upload Config** to restore previously saved settings |
| 10 | 1 | Click **Run Evaluation**. (To generate a GeoTIFF instead, use the separate **Create Map** group below the button — this requires a prior evaluation run.) |
| 11 | 4 | Watch the progress log — it shows tile fetching, point extraction, and classifier training in real time. You can click **Cancel** to stop at any time. |
| 12 | 5 | The learning curve builds up as each training percentage completes — one line per classifier. (In k-fold mode you instead get a per-fold table and a bar chart.) A **PNG** and a **CSV** button on the panel export the chart and its data. |
| 13 | 6 | When training finishes, a confusion matrix appears showing which classes the classifier got right and which it confused. Use the dropdown to switch classifiers, **%** to toggle counts/percentages, **View** for a full-size version, and **PNG** / **CSV** to export it. |

### Available Classifiers

TEE offers several classifiers with different strengths. If you're not sure which to use, start with **Random Forest** and **k-NN** — they're fast and work well in most situations.

| Classifier | Type | When to use |
|-----------|------|-------------|
| **k-NN** | Pixel | Fast, simple baseline. Good for a quick first look. |
| **Random Forest** | Pixel | Reliable workhorse — strong performance at all training sizes. |
| **XGBoost** | Pixel | Often the most accurate pixel classifier. Slightly slower to train. |
| **MLP** | Pixel | Neural network — needs more data to converge but can capture complex patterns. |
| **Deep MLP (BatchNorm)** | Pixel | Larger neural network (BatchNorm + Dropout + AdamW), generally more accurate than MLP given enough training data, but slower and requires PyTorch. **Classification only** — see [Regression](#regression). |
| **Spatial MLP (3×3)** | Neighbourhood | Like MLP but uses a 3×3 pixel neighbourhood, capturing local spatial context. |
| **Spatial MLP (5×5)** | Neighbourhood | Uses a wider 5×5 neighbourhood for more spatial context. |
| **U-Net** | Patch-based | Deep learning model that processes 256×256 image patches. Best accuracy for spatially complex habitats. Requires PyTorch; benefits greatly from a GPU. |

**Pixel classifiers** (k-NN, Random Forest, XGBoost, MLP, Deep MLP) look at each pixel independently. They're fast and memory-efficient, even for country-scale datasets.

**Deep MLP** is a heavier alternative to MLP: the same hidden-layer idea, but each layer adds batch normalization and dropout, trained with AdamW and (internally) checkpointed against a held-out validation split rather than just keeping the final epoch's weights. It needs PyTorch (see the [PyTorch note](#compute-server-setup) in Compute Server Setup) and more training data than plain MLP to show its advantage — on a small evaluation it may only edge out MLP slightly, or not at all; it's worth trying at larger training-data sizes and comparing the two on your own learning curve rather than assuming it wins.

**Deep MLP is classification-only.** There is no Deep MLP regressor. Once TEE knows the task is regression (forced, or auto-detected on a previous run), the checkbox is greyed out; if it is ticked anyway, the run skips it with a status message in the progress log. Use MLP for a neural-network regressor.

**Spatial classifiers** (Spatial MLP, U-Net) consider each pixel together with its neighbours, so they can learn patterns like "grassland next to woodland edge". They need to download actual satellite embedding tiles from GeoTessera, which takes longer, but can achieve higher accuracy for classes where spatial context matters. They are automatically skipped (with a note in the progress log) whenever the test set is a separate region or a separate year — see [Spatial Train/Test Split](#spatial-train-test-split-optional) and [Train/Test Years](#train-test-years-optional).

### Classifier Parameters

Each classifier has adjustable parameters. Click the **...** button next to a classifier name in the controls panel to expand the parameter inputs. The defaults work well for most cases, but you can tune them if needed:

| Classifier | Parameter | Default | What it controls |
|-----------|-----------|---------|-----------------|
| k-NN | Neighbors | 5 | How many nearby training points to consider for each prediction. Higher values smooth the decision boundary. |
| k-NN | Weights | uniform | Whether closer neighbours count more (`distance`) or all count equally (`uniform`). |
| Random Forest | Trees | 100 | More trees = more robust but slower. 100 is usually plenty. |
| Random Forest | Max depth | None | How deep each decision tree can grow. `None` means unlimited — the tree grows until it perfectly fits the data. |
| XGBoost | Rounds | 100 | Number of boosting iterations. More rounds = more complex model. |
| XGBoost | Learning rate | 0.3 | How much each round adjusts the model. Smaller values are more cautious but may need more rounds. |
| XGBoost | Max depth | 6 | Maximum depth of each tree. Deeper trees can capture more complex patterns but risk overfitting. |
| MLP | Hidden layers | 64, 32 | Size of the neural network's hidden layers. Larger = more capacity but slower. |
| MLP | Max iterations | 200 | Maximum training iterations (epochs). |
| Deep MLP (BatchNorm) | Hidden layers | 512, 256 | Size of the hidden layers (each followed by batch norm, ReLU, and dropout). |
| Deep MLP (BatchNorm) | Epochs | 150 | Number of training passes over the data. |
| Deep MLP (BatchNorm) | Dropout | 0.3 | Fraction of hidden units randomly zeroed each step, to reduce overfitting. |
| Deep MLP (BatchNorm) | Weight decay | 0.01 | L2 regularisation strength used by the AdamW optimiser. |
| Spatial MLP (3×3) | Hidden layers | 256, 128 | Hidden layers for the 3×3 spatial variant (larger because the input is 9× wider). |
| Spatial MLP (3×3) | Max iterations | 300 | Maximum training iterations. |
| Spatial MLP (5×5) | Hidden layers | 512, 256 | Hidden layers for the 5×5 spatial variant. |
| Spatial MLP (5×5) | Max iterations | 400 | Maximum training iterations. |
| U-Net | Epochs | 50 | Number of training passes over the data. |
| U-Net | Learning rate | 0.001 | Step size for the neural network optimiser. |
| U-Net | Depth | 3 | Number of encoder/decoder levels. Deeper = captures larger-scale patterns. |
| U-Net | Base filters | 64 | Number of feature channels in the first layer. Doubles at each level. |
| U-Net | Max train patches | no limit | Learning curve only. Caps how many patches U-Net trains on at each step; blank trains on the requested percentage of all extracted patches. |
| U-Net | Max test patches | no limit | Learning curve only. Caps how many patches U-Net is tested on at each step; blank tests on every patch not used for training. A small cap leaves many classes with no test samples, so their confusion-matrix rows show 0. The progress log reports the actual counts at each step. |

### Hyperparameter Variants

Want to compare the same classifier with different settings — for example, Random Forest with 50 trees vs 200 trees? Click the **+** button next to a classifier to add a **variant**. Each variant runs as a separate line on the learning curve, labelled with a suffix (v1, v2, etc.). This lets you compare settings side-by-side in a single evaluation run without having to re-upload your data.

Click **×** on a variant row to remove it.

### Task Type (Classification vs Regression)

TEE looks at the **Class field** you selected and decides whether this is a **classification** problem (distinct habitat classes) or a **regression** problem (a continuous quantity like canopy height, biomass or carbon). The rule: a non-numeric field, or a numeric field with **20 or fewer distinct values**, is treated as classification; a numeric field with more than 20 distinct values is treated as regression.

That rule occasionally gets it wrong — most often when a genuinely continuous field has been **coarsely binned or rounded** (heights rounded to the nearest metre, say, giving only a few dozen repeated values). Use the **Task type** dropdown to override it:

| Setting | Effect |
|---------|--------|
| **Auto-detect from field** (default) | Apply the rule above |
| **Force classification** | Treat the field's values as class labels |
| **Force regression** | Treat the field as a continuous target, even if it has few distinct values |

The choice applies to **both** the evaluation and [Create Map](#create-map-geotiff-generation), so the map can't end up disagreeing with the run that produced its scores. The hint line under the dropdown shows what was detected (or that you've forced it). If a map is ever generated as a different task than the evaluation ran as, the status line says so in red.

### Sampling Strategy

When your shapefile covers a large area, TEE samples random points from within the polygons rather than using every single pixel (which could be millions). The **Sampling** dropdown controls how those points are distributed across your classes:

| Strategy | What it does | When to use |
|----------|-------------|-------------|
| **Sqrt-proportional** (default) | Points proportional to the square root of each class's area. Rare classes get a minimum of 50 points. | Best all-round choice — large classes still get more points, but rare classes aren't starved of training data. |
| **Proportional** | Points directly proportional to each class's area. Minimum 50 per class. | When you care most about accuracy on the dominant classes and are less concerned about rare ones. |
| **Equal** | Every class gets the same number of points, regardless of area. | When every class matters equally, even very rare ones. |

> **Note on F1 scores:** With **equal** sampling, Macro F1 and Weighted F1 are identical because all classes have the same sample size. Use sqrt-proportional or proportional if you want a meaningful distinction between Macro and Weighted F1.

### Spatial/U-Net Patches

When you select Spatial MLP or U-Net, TEE needs to download actual embedding tiles from GeoTessera and cut out 256×256 pixel patches (each covering about 2.5km × 2.5km at 10m resolution) from areas where your habitat labels exist.

| Setting | Default | What it controls |
|---------|---------|-----------------|
| **Max spatial/U-Net patches** | 500 | How many patches to extract. More patches = better accuracy but longer download and training time. Minimum 100. |
| **Max Spatial MLP training points** | 50,000 | Spatial MLP trains on at most this many points (a pixel plus its neighbourhood), chosen at random; each is then flipped into 4 training examples. A learning-curve step that would use more trains on the same capped set, so the curve flattens above this value. Blank = no limit. Larger values need more memory and time. |
| **Spatial features per patch** | 5,000 | How many labelled pixels in each patch become Spatial MLP points, chosen at random (a fully labelled 256×256 patch has 65,536). Blank = every labelled pixel. Larger values need more memory. |

Tiles are sampled from across the shapefile area so patches come from diverse geographic regions (each tile contributes up to Max patches ÷ number of tiles, and at least 5). During U-Net training, each patch is augmented 16× (4 rotations × 2 flips × 2 noise levels) to increase the effective training set size.

> **Tip:** If you only want to test pixel classifiers (k-NN, Random Forest, etc.), you don't need spatial patches at all — uncheck Spatial MLP and U-Net, and the evaluation will be much faster since no tiles need to be downloaded.

### Spatial Train/Test Split (optional)

By default, TEE randomly splits your data into training and testing sets. This is fine for a quick check, but it can give **overly optimistic results** because nearby pixels tend to look similar — if a pixel in the training set is right next to a pixel in the test set, the classifier can "cheat" by relying on geographic proximity rather than actually learning what the habitat looks like. Ecologists call this **spatial autocorrelation**.

To get a more honest evaluation, you can draw **separate geographic regions** for training and testing:

1. In the validation controls, find **Spatial split (optional)**
2. Select **Train area (blue)** from the dropdown — your cursor changes to a crosshair and the Satellite panel switches to drawing mode (you can't pan it while drawing)
3. Drag to draw one or more rectangles on the satellite map covering your training region (e.g., the northern half of your study area). Drawing stays armed so you can add several.
4. Switch to **Test area (yellow)** and draw rectangles for your test region (e.g., the southern half)
5. Press **Esc** when you're done drawing — this exits drawing mode and restores panning on the Satellite panel. (A reminder is shown under the dropdown while you're drawing.)
6. Click **Run Evaluation** — the classifier will only train on data inside the blue boxes and only test on data inside the yellow boxes

| Area type | Colour | Purpose |
|-----------|--------|---------|
| **Train** | Blue | Training data is drawn from inside these rectangles. The learning curve shows what happens as you use more of this training pool. |
| **Test** | Yellow | Test data comes from these rectangles. The test set stays fixed — it's not subsampled at different training percentages. |
| **Map** | Green | Areas where you want to generate a classification GeoTIFF (see [Create Map](#create-map-geotiff-generation) below). |

**How the spatial split works:**
- If a polygon falls in both a train and a test rectangle, it goes to the training set (training takes priority)
- Polygons outside all rectangles are ignored
- **Esc** leaves drawing mode and re-enables panning on the Satellite panel
- Click any rectangle on the map to delete it; click **Clear** to remove all rectangles
- If you don't draw any rectangles and click Run, TEE will ask if you want to proceed with a random split
- Your bounding boxes are saved when you use Generate Config / Upload Config
- **Spatial classifiers (Spatial MLP 3×3, Spatial MLP 5×5, U-Net) are skipped** when you use a spatial split, with a status message in the progress log. They need a neighbourhood of features around every pixel, which a fixed held-out test region can't reliably provide; the pixel classifiers still run as normal.
- The spatial split applies to the **learning curve** only. [K-fold cross-validation](#evaluation-method-learning-curve-or-k-fold) ignores the train/test rectangles (it cross-validates over all labelled pixels); if you have rectangles drawn and switch to k-fold, TEE warns you before it runs. The green **Map area** rectangles are unaffected — they're only for Create Map.

> **Tip:** For a meaningful spatial cross-validation, make sure the train and test regions are geographically separated — for example, train on the north and test on the south, or train on lowland and test on upland areas.

### Train/Test Years (optional)

By default, **Year of training** and **Year of test** are both set to the same year, and evaluation works exactly as described above — one year's embeddings, split into train/test either randomly or by the spatial regions you draw.

Set them to *different* years to test **temporal robustness**: train a classifier on one year's embeddings and score it against a different year's embeddings at the same locations. This answers a different question than the spatial split above — not "does this generalise to a new place?" but "does this still work in a different year?" (e.g. after a drought, a land-management change, or just normal year-to-year variation in the satellite data).

![Year of training and Year of test selectors](images/validation_train_test_year.png)

**How it combines with the spatial split:**

| Spatial split drawn? | What happens |
|-----------------------|---------------|
| No | Every labelled point is used **both** as a training example (at the training year) and as a test example (re-fetched at the test year) — the most direct read on "does training transfer to another year?" |
| Yes | The train region uses the training year as before; only the **test region** (yellow rectangles) is re-fetched at the test year. Train and test stay geographically separated *and* temporally separated. |

Since a different test year needs its own embeddings fetch, expect evaluation to take a bit longer than a same-year run — TEE fetches training-year embeddings as usual, then a second time for the test year, before the learning curve starts (you'll see this as a "Fetching test-year (…) embeddings…" status line). The results panel and final status line label runs with different years clearly, e.g. "trained 2024 → tested 2023".

As with the spatial split, **spatial classifiers (Spatial MLP, U-Net) are skipped** when the test year differs from the training year — the progress log says so — because they rely on a fixed random split of their own training pixels, which a separate test set removes. The pixel classifiers run normally.

> **Tip:** A noticeably lower F1 when testing on a different year than you trained on is a meaningful signal in itself — it quantifies how much the satellite embeddings (or the habitat itself) actually changed between those years, similar to how the gap between random-split and spatial-split accuracy quantifies spatial autocorrelation.

> **Generate Config / Upload Config:** the downloaded config file doesn't yet distinguish training and test years — uploading a saved config sets both selectors to the same saved value.

### Separate Test File (optional)

The train/test-years feature above re-uses the **same ground-truth points** at a different year — it assumes your labels are still correct in the test year. If the land *itself* changed between surveys (a field became a solar farm, a path eroded), you instead want **new labels from a repeat survey**.

For that, upload a **separate held-out test shapefile** in the **Test Ground Truth** drop zone (below the training upload). When a test file is present:

- it becomes the fixed test set, sampled at the **Year of test** — so with a repeat survey from year B and training data from year A, you get a genuine between-year transfer test with real surface change in the data;
- pick the **Test class field** (defaults to the same column name as the training class field);
- the drawn **train/test rectangles are ignored** (a real test file supersedes a spatial split);
- **spatial classifiers (Spatial MLP, U-Net) are skipped**, same as the other fixed-test-set modes;
- for classification, the test file's classes must be a **subset of the training classes** — an unknown class is an error;
- **k-fold cross-validation ignores it** (k-fold makes its own folds); the log says so.

The results panel notes the split, e.g. *"Held-out test file: 4,102 test points at 2020 vs 38,540 training points."* Use per-drop-zone **Clear** buttons to remove the training or the test files independently.

### Worked Example: austria.zip

TEE ships a ready-to-use sample dataset — [download austria.zip](/sample-data/austria.zip) — so you can try a full evaluation, including a spatial split, without needing your own shapefile.

**What's in it:** 42,789 agricultural field polygons from Austria's INVEKOS system (the EU farm-subsidy declarations), just east of Vienna — roughly 16.36°E–17.05°E, 48.06°N–48.48°N. The original 153 German crop-type declarations have been grouped into 17 broader crop classes.

**Which year to use: 2022.** The declarations are from the **2022** INVEKOS submission, so 2022 is the only year whose embeddings actually describe the crop each label names. Because crops rotate annually, a later year measures a different planting: on an identical run, weighted F1 falls from ~0.78 with 2022 embeddings to ~0.30 with 2024. This is the single most common way to get a surprisingly low score on this dataset.

**Which field to use:** the shapefile carries several attribute columns; use **`HabUK`** as the class field (or the equivalent `HabUKcode`, if you prefer short codes like `AC01`):

| Column | Contents | Use for evaluation? |
|--------|----------|---------------------|
| `HabUK` | 17 crop-group names (e.g. "Legume", "Corn", "Winter Grain") | **Yes** — this is the intended class field |
| `HabUKcode` | Same 17 groups, as short codes `AC01`–`AC17` | Yes, if you prefer codes to names |
| `Habitat` / `NVC` | 153 raw German crop declarations (unsimplified) | Not recommended for a first run — too fine-grained, many classes have very few fields |

The 17 classes are unevenly sized (from 150 fields for `AC06` Mustard up to 10,874 for `AC04` Winter Grain) — a realistic test of how classifiers handle class imbalance. The **sqrt-proportional** sampling strategy (the default) is a reasonable starting point.

That imbalance is also why the **Macro F1 / Weighted F1** selector above the chart matters so much here — macro and weighted F1 can differ enormously on data this skewed, so check which one you're reading before drawing conclusions from a low number.

**Doing a spatial split:** field boundaries reflect real farm/parcel layout, so nearby fields often share the same crop due to local rotation and farm management — exactly the kind of spatial autocorrelation the [Spatial Train/Test Split](#spatial-train-test-split-optional) feature above is for. The dataset is wider east–west (~0.69°) than north–south (~0.42°), so a simple east/west split works well:

1. Upload `austria.zip` — its polygons appear as red outlines on the satellite map, roughly centred around 16.7°E, 48.27°N
2. Select **Train area (blue)** and draw a rectangle over the **western half** of the red outlines (up to about 16.7°E)
3. Select **Test area (yellow)** and draw a rectangle over the **eastern half** (from about 16.7°E onward), covering the full north–south extent
4. Run the evaluation — compare the resulting accuracy against a run with no spatial split (random split) on the same data. Expect the spatial-split numbers to be somewhat lower — that's the honest estimate; a big gap between the two indicates the random split was overly optimistic due to autocorrelation

### Worked Example: gothenburg.zip

A second, much smaller sample — [download gothenburg.zip](/sample-data/gothenburg.zip) (0.5 MB) — covers a city instead of farmland. It was contributed by TEE users at Chalmers University of Technology (see **Made by** below).

**What's in it:** 7,483 polygons in 5 land-cover classes, labelling about 81 % of a 5 km × 5 km viewport in central Gothenburg, Sweden (11.925°E–12.009°E, 57.685°N–57.730°N). The labels were drawn by hand in TEE's [manual labelling](#manual-labelling) mode over the satellite basemap and checked by eye. The polygons follow the pixel edges of a TEE viewport grid at those bounds; pixels without a polygon are unlabelled, not a "background" class.

**Field and year:** use field **`name`** (or `class_id`, the same classes as numbers 1–5) and year **2024**, the embedding year the labels were made with.

| Class (`name`) | Polygons | Labelled pixels |
|----------------|----------|-----------------|
| STREET | 2,766 | 66,903 |
| BUILDINGS | 2,742 | 54,392 |
| FOREST | 1,869 | 49,832 |
| RIVER | 85 | 16,561 |
| FOOTBALL FIELD | 21 | 1,015 |

FOOTBALL FIELD is tiny next to the other classes, so read macro F1 and the per-class results, not only the overall score.

**As manual labels:** the same zip can be loaded with **Import** in the labelling toolbar (ESRI Shapefile). On a viewport with the bounds above, each class comes in as its own label colour — useful for comparing auto-label clusters with a ground truth.

**Where FOREST comes from:** part of FOREST started as a cluster of TEE's k-means auto-label that was promoted to a label, then checked by eye and corrected by hand like the rest; 13,162 of its 49,832 pixels come only from those polygons. Worth knowing if you score methods built on the same embeddings.

**Made by** Christopher Kröss, Alice Piacentini, Isabel Reguera and Elias Svensson (TESSERA Clusterings project, Chalmers University of Technology, DAT300/DIT616, autumn 2026), as the ground truth for scoring TEE's auto-label clustering. The `README.txt` inside the zip describes how it was made.

### Evaluation Method: Learning Curve or K-Fold

The **Evaluation method** dropdown chooses how classifiers are scored:

| Method | What it does | When to use |
|--------|-------------|-------------|
| **Learning curve** (default) | Trains at increasing fractions of the data (1%–80%, or up to 100% when the test set is separate) with repeated random resamples, against a held-out (or spatial) test set. The output is a curve of accuracy vs training size. | You want to see whether you have *enough* labels, or how quickly the classifier learns. |
| **K-fold cross-validation** | Splits the **sampled** labelled pixels into *k* folds; each fold is held out once for testing while the other *k*−1 train. Reports the mean ± standard deviation across folds. | You want a single robust accuracy estimate that uses every sampled pixel for both training and testing. |

When you pick **K-fold cross-validation**, a **Folds (k)** box appears (2–20, default 5).

#### What gets split

Not every pixel in your shapefile — the points that **Max pixel samples** and **Sampling strategy** already drew from your polygons (exactly as for a learning-curve run). K-fold then partitions *that* set. It **ignores the train/test rectangles** entirely (a spatial split doesn't apply here); if you have rectangles drawn and switch to k-fold, TEE warns you first.

It supports the **pixel classifiers** (k-NN, Random Forest, XGBoost, MLP, Deep MLP) **and the Spatial MLP models** (3×3, 5×5). **U-Net is not available in k-fold mode** — it trains on 256×256 image patches, not points, so there is no point-based fold split for it; use the learning curve to evaluate U-Net. If U-Net is ticked when you run a k-fold evaluation it is dropped with a note in the log.

Spatial MLP in k-fold cross-validates over its **neighbourhood-feature points** — a *different*, generally larger set than the pixel points, extracted from the same downloaded 256×256 tile crops (up to **Spatial features per patch** labelled pixels each, default 5,000). Picking k-fold with a Spatial MLP model therefore triggers the tile download, so the run is slower than a pixel-only k-fold run.

#### How the folds are chosen

TEE uses scikit-learn's standard splitters:

| Task | Splitter |
|------|----------|
| Classification | `StratifiedKFold(n_splits=k, shuffle=True, random_state=seed)` |
| Regression | `KFold(n_splits=k, shuffle=True, random_state=seed)` |

- **The order is shuffled first, seeded by the [Random seed](#reproducibility-the-random-seed).** Same seed + same data → the same folds every time; change the seed to get a different partition.
- Each fold holds ≈ N⁄k of the points; the first (N mod k) folds get one extra.
- **Regression (`KFold`)**: the point indices are permuted, then cut into *k* contiguous blocks.
- **Classification (`StratifiedKFold`)**: within *each class*, that class's points are shuffled and dealt across the *k* folds, so every fold ends up with roughly the same class proportions as the full sample. If a class has **fewer than *k* points**, it can't appear in every fold — it will be missing from some training folds (the run continues; scikit-learn just warns).
- Each fold is the **test set exactly once**; the other *k*−1 folds are the training set. **Every sampled point is predicted exactly once**, as a held-out point.
- If **Max pixel samples** is set *and* a fold's training set (the *k*−1 folds' worth) still exceeds it, that training set is randomly subsampled down to the cap, seeded per fold. In practice the sample drawn upstream is already under the cap, so this rarely fires.
- **Spatial MLP** runs its *own* `StratifiedKFold` / `KFold` over the neighbourhood-feature points — an independent partition of a different set, seeded from the same **Random seed**. Each training fold then gets the same 4× flip augmentation the learning curve uses before the model is fitted. So in a run with both pixel and Spatial MLP models, "fold 3" is not the same held-out geography across the two families — each is a mean ± std over its own *k* folds.

#### What you get

Per fold: a fresh model (seeded), fitted on the *k*−1 training folds and predicted on the held-out fold. Classification labels are internally remapped to a contiguous range for the fit (XGBoost requires it) and mapped back. Per-fold metrics are macro F1 + weighted F1 (classification) or R² / RMSE / MAE (regression); a model that errors on a fold gets zeros for that fold, logged.

The panel then shows a **per-fold table**, a **"Mean ± std" summary row**, and a **bar chart** of the mean score per model (in place of a learning curve). The **confusion matrix** is the *k* per-fold matrices summed. **PNG** / **CSV** export work as for a learning-curve run (the CSV has one row per fold plus the summary).

#### K-fold is *not* a spatial split

Folds are assigned by **random shuffling of points, not by geography**. Two points from neighbouring locations — or from the same polygon — can land in different folds (one training, one test). So k-fold here carries the **same spatial-autocorrelation optimism as a random train/test split**: nearby points that look alike can let the model "cheat". If you need a spatially honest estimate, turn on [Spatial k-fold](#spatial-k-fold-a-geographic-split) or [Group by Field](#group-by-field-avoiding-within-field-leakage) below, or use the **learning curve** with a [Spatial Train/Test Split](#spatial-train-test-split-optional). K-fold's advantage is a **lower-variance estimate that tests on every sampled point**, not spatial rigour.

For **Spatial MLP** this is doubly true: its features are 3×3 or 5×5 windows, so neighbouring windows overlap in the pixels they see, and two windows that straddle a fold boundary share input — the optimism is larger than for the pixel models. Treat a k-fold Spatial MLP score as a best case.

### Spatial k-fold (a geographic split)

K-fold's own random shuffling has no notion of location at all — see [K-fold is not a spatial split](#k-fold-is-not-a-spatial-split) above. Tick **Spatial k-fold (geographic split)**, shown once you pick K-fold cross-validation, to fix that: each sampled point is assigned to one of *k* geographic blocks (grouped by location, not by class), and no block's points ever appear in more than one fold.

- **Off by default**, same reasoning as Group by Field below — it changes every reported k-fold score, usually downward.
- **K-fold only** — the learning curve already has its own geographic split, [Spatial Train/Test Split](#spatial-train-test-split-optional).
- **Don't tick it together with Group by Field.** Only one grouping can drive a single split, so asking for both [stops the run](#when-a-setting-cannot-be-applied-the-run-stops); untick one.
- **Never falls back to plain k-fold.** If your points are too tightly clustered to form *k* distinct geographic blocks, the run stops and tells you (try a smaller *k*). It does the same if you have also ticked a Spatial MLP model, whose neighbourhood points can't be grouped by location; untick Spatial MLP for a spatial k-fold.
- **Regression works too.** Spatial k-fold applies to a continuous target (it uses scikit-learn's `GroupKFold`), unlike Group by Field.

### Group by Field (avoiding within-field leakage)

By default, both evaluation methods split at the level of individual **pixels**, not whole **fields** (shapefile polygons). Because embeddings from the same field are usually very similar to each other, a model can end up partly "recognizing the field" rather than genuinely learning what the habitat looks like — if some of a field's pixels are in training and others in testing, the model gets an unfair hint. This makes reported scores **optimistic**: on a real test (Austrian crop data, ~78,000 labelled pixels), turning this on dropped macro F1 by roughly **0.03** for the same data and the same models.

Tick **Group by field (no leakage)**, next to the evaluation method, to fix this: every field's pixels are kept entirely on one side of the split — in the learning curve, a fixed set of held-out fields (about 20% of them) never contributes a training pixel at any training percentage; in k-fold, no field's pixels ever appear in more than one fold.

- **Off by default.** This is a real change to what your score means, and it usually goes down — so it's your choice to opt in, not a silent change to numbers you've already recorded.
- **Classification only** — not yet available for regression.
- **Not combinable with a test set fixed some other way** — a [Spatial Train/Test Split](#spatial-train-test-split-optional), different [train/test years](#train-test-years-optional), a [separate test file](#separate-test-file-optional), [Spatial k-fold](#spatial-k-fold-a-geographic-split) or the [Area-Stratified Split](#area-stratified-split-30-per-class-optional). Ticking it with any of those [stops the run](#when-a-setting-cannot-be-applied-the-run-stops) with a message saying which; untick one of the two.
- If the run can't find which field each pixel came from (e.g. right after a config upload that hits the result cache), it stops and asks you to re-run, rather than quietly running without grouping.

If your F1/R² drops noticeably when you turn this on, that's the more honest number, not a bug — it means the un-grouped score was benefiting from the model recognizing fields it had already partly seen.

### When a setting cannot be applied (the run stops)

If you ask for a split setting — Spatial k-fold, Group by Field, the Area-Stratified Split, a different test year or a separate test file — and the run can't apply it, **the run stops with an error** before producing any score. The message names the setting and the reason, for example *"Run stopped: you asked for Spatial k-fold, but this run can't apply it. Spatial k-fold ignored — only 3 distinct spatial blocks for k=5 folds (points too clustered); try a smaller k."* Change the setting and run again.

Asking for two settings that can't both drive the same split (e.g. Spatial k-fold *and* Group by Field) stops the run in the same way.

This is deliberate: earlier versions carried on with a different split and only mentioned it in a passing status line, so a run's scores could look as though they came from the split you asked for when they didn't. (Requires a compute server running tessera-eval 1.19.0 or later.)

**Checking what a run actually did.** **Export Results** saves a JSON file that records:

| Field | What it tells you |
|-------|-------------------|
| `split_applied` | The split the server actually used: `spatial_kfold`, `group_by_field`, `area_stratified_split`, `spatial_split`, `year_split`, `file_split`, or `random` (plain shuffled k-fold / random learning-curve split). |
| `settings_requested` | What the run was asked to do (evaluation mode, Spatial k-fold, Group by Field, years, test file, …). |
| `tessera_eval_version` | The version of tessera-eval on the compute server that ran it. If this is missing, your compute server is older than 1.19.0 — update it. |
| `warnings` | Any other warnings shown under the Done line. |

For a paper, quote `split_applied` from the exported file rather than the checkboxes you remember ticking.

### Area-Stratified Split (30% per class, optional)

Group by Field above fixes *leakage* (a field's pixels never crossing the split) but says
nothing about *how much* of each class ends up in training — that's still governed by
[Sampling Strategy](#sampling-strategy)'s shared point budget, so a rare class can still end
up thin on training data purely because it's rare. This option fixes that too, by
reproducing the TESSERA paper's own Austrian-crop split exactly rather than approximating
it: **30% of each class's field *area*** goes to training, the rest split 1/7 val, 6/7 test
— computed **independently per class**, so a class's training share never depends on how
common any other class is.

Tick **Area-stratified split (30% train / class)**, next to Group by Field, to use it.

- **Off by default.** Like Group by Field, this is a real, deliberate change to what your
  score means — whole fields are shuffled (by the random seed) then walked in area order
  per class, so which fields land in train vs. test is randomized but reproducible.
- **Field-level, like Group by Field** — a field's pixels never cross the split — but the
  *rule* is different: Group by Field holds out a random ~20% of fields overall; this fixes
  a 30% *area quota per class*. Rare and common classes are treated identically as a
  fraction of themselves, not as a shared competition for one pooled budget the way
  [Sampling Strategy](#sampling-strategy)'s Equal/Sqrt/Proportional choice is.
- **This is the literal paper protocol, not a way to raise your score.** On a real run it
  actually scored *lower* than TEE's plain defaults, not higher — a stricter, less
  leakage-prone split isn't the same thing as a better one. Use this option when you
  specifically want the paper's exact split rule reproduced, not to chase a higher number.
- **Classification only, learning curve only** — a per-class area quota has no meaning for
  a continuous regression target, and k-fold makes its own folds.
- **Not combinable** with Group by Field, Spatial k-fold, a drawn Spatial Train/Test
  Split, different train/test years, or a separate test file — only one fixed test set can
  drive a single run, so setting more than one [stops the run](#when-a-setting-cannot-be-applied-the-run-stops)
  with a message saying which to drop.
- **The 10% "val" share is computed but not otherwise used** — TEE's learning curve has no
  top-level validation step of its own (`deep_mlp` still does its own internal held-out
  split for checkpoint selection, from whichever training percentage it's handed), so those
  points are simply excluded from both the train and test pools rather than silently
  folded into either — keeping the reported 30% train / 60% test split an honest match to
  the paper's own ratios.
- A class with very few fields can end up with an empty val (or even test) bucket for that
  class specifically — a real consequence of having only a handful of fields to split, not
  a bug.

The results panel notes the split, e.g. *"Area-stratified split (30% train / class): 52,616
training, 109,674 test pixels."*

### Reproducibility: The Random Seed

Every random step in a run — which points get sampled from your polygons, the learning-curve resamples, the k-fold splits, and each model's own internal randomness — is driven by a single **Random seed** (default 42). Run the same data with the same seed and the same settings and you get **identical** numbers.

- The seed is also used by **Download Models** and **Create Map**, so a downloaded model and a map match the run that scored them.
- It's saved in [config files](#config-files) and available on the [CLI](#cli-for-headless-evaluation) as `--seed`.
- Changing the seed is the right way to check how *sensitive* a result is to the luck of the draw — run it two or three times with different seeds and see how much the scores move.

### Understanding the Learning Curve

The learning curve is the main output of a **learning-curve** evaluation. It shows how well each classifier performs as it gets access to more training data:

![Example learning curve](images/learning_curve.png)

- **X axis**: percentage of the training data used, from 1% up to 80%. With a random split the remaining 20% is the test set, so 80% is the most that can be trained on. When the test set is separate (spatial rectangles, a different test year, a test file, area-stratified split or group-by-field holdout), the curve goes up to 100% of the training data. Every step uses the same number of repeated runs.
- **Y axis**: F1 score — a measure of accuracy from 0 (worst) to 1 (perfect). The shaded band around each line shows ±1 standard deviation across repeated runs.
- **Steeper curves** mean the embeddings separate your classes well even with very little training data — a good sign
- **Flat curves at low F1** suggest the classes are hard to distinguish, or you may need different training features
- Use the dropdown to toggle between **Macro F1** (average across all classes equally) and **Weighted F1** (weighted by class size)
- **PNG** saves the chart as an image at roughly 3× the on-screen size (usable in a figure or slide); **CSV** saves the underlying numbers — one row per training-percentage per model (or, in [k-fold](#evaluation-method-learning-curve-or-k-fold) mode, one row per fold plus a mean ± std summary)

### Confusion Matrix

The confusion matrix shows, for each true habitat class, how the classifier predicted it. It appears in Panel 6 after the evaluation finishes.

- **Rows** = the true class (what the habitat actually is)
- **Columns** = the predicted class (what the classifier thought it was)
- **Green cells on the diagonal** = correct predictions
- **Red cells off the diagonal** = mistakes — e.g., the classifier confused "Improved grassland" with "Arable"
- Click **%** to switch between raw counts and percentages
- Click **View** to open a full-screen version (useful when you have many classes)
- Use the **Classifier dropdown** to see the confusion matrix for different classifiers
- **PNG** saves the matrix as a high-resolution image (redrawn from the numbers, not a screenshot); **CSV** saves it as raw counts, with predicted classes across the top row and actual classes down the first column

### Downloading Trained Models

After an evaluation, click **Download Models** in the header bar. TEE trains each classifier on the full dataset (during the evaluation, it only trains on subsets for the learning curve), then downloads a `.joblib` file for each one. You can use these in your own Python scripts:

```python
import joblib
d = joblib.load("rf_model.joblib")
clf = d["model"]          # the trained classifier
names = d["class_names"]  # e.g. ["Grassland", "Urban", "Woodland"]
predictions = clf.predict(embeddings)  # embeddings shape: (N, 128)
```

### Create Map (GeoTIFF Generation)

After running an evaluation, you can generate a **classification map** — a GeoTIFF file where every pixel is labelled with a predicted habitat class. You can open this in QGIS or any other GIS software.

1. In the **Spatial split** dropdown, select **Map area (green)** and drag to draw one or more rectangles covering the area you want to classify, then press **Esc** to leave drawing mode (so you can pan the Satellite panel again)
2. Make sure you've already run an evaluation (so the training data is cached)
3. In the **Create Map** group (below Run Evaluation), set:
   - **Map model** — which classifier to train and predict with (see [Choosing the map model](#choosing-the-map-model) below)
   - *(Optional)* **Map year** — to predict on a different year than the model was trained on, see [Mapping a Different Year](#mapping-a-different-year-cross-year-inference) below
4. Click **Create Map**
5. TEE trains the chosen classifier on all available labels, then predicts every pixel inside the green rectangles
6. The resulting GeoTIFF downloads automatically to your computer
7. A quick **preview** of each map also appears on the Satellite panel — see [Map preview](#map-preview) below

#### Choosing the map model

The **Map model** dropdown lists every **pixel classifier you have ticked** (k-NN, Random Forest, XGBoost, MLP, Deep MLP), each annotated with its score from the last evaluation (F1 for classification, R² for regression):

- **Auto (best from last run)** — the default. Uses whichever ticked pixel classifier scored highest in the last evaluation.
- **A specific model** — pin the map to that one regardless of scores.

Only one model generates the map. Spatial MLP and U-Net never appear here — they can't generate maps (see [Limitations](#limitations) below). The list refreshes when you tick/untick classifiers or finish a run.

**What you get:**
- A single-band GeoTIFF file (one pixel = one habitat class)
- Pixel values are class IDs (1, 2, 3, ...) with 0 meaning "no data"
- Class names are stored as metadata tags in the file (`class_1`, `class_2`, etc.), along with `classifier`, `train_year`, and `map_year`
- The coordinate system is the **native UTM zone** of the source embeddings — the model predicts directly on that grid, with no embedding resampling. If a map area spans more than one UTM zone, the file uses the majority zone and only the minority-zone blocks' predictions are reprojected into it (never the embeddings themselves).
- Compressed with DEFLATE for small file sizes
- For a **regression** map (continuous target field), pixels are float32 with NaN for no-data. By default predictions are **clamped to the range of the training targets** — a random-forest or MLP regressor can otherwise extrapolate to physically impossible values (negative heights, biomass above anything observed) on land unlike its training data. The clamp bounds are written as `clamp_min` / `clamp_max` tags and shown in the progress log. Uncheck **Clamp regression output to the training range** (next to the Create Map button) to write the raw predictions instead — useful for seeing *where* a model extrapolates, at the cost of some physically implausible values. Classification maps are unaffected by this checkbox.

#### Limitations

- **Pixel classifiers only** (k-NN, Random Forest, XGBoost, MLP, Deep MLP). Spatial MLP and U-Net are not supported for map generation: Spatial MLP would need the 9× or 25× wider neighbourhood feature computed for *every* pixel in the area (a large memory cost) plus overlap handling at chunk edges, and neither has been built. U-Net is convolutional and could in principle do dense prediction, but the map pipeline was never wired to it and it needs a GPU. If none of your ticked classifiers is a pixel model, Create Map tells you to tick one.
- Very large areas are processed in chunks, so country-scale maps will take some time.
- You must have run an evaluation first, so TEE has cached training vectors and labels.

#### Map preview

As each map area finishes, TEE also drops a **coloured preview overlay** onto the Satellite panel so you can check the result in place, without downloading the GeoTIFF and opening it in a GIS. A small **floating widget** appears in the bottom-right corner of the window (not on the panel, so it doesn't cover the map) with:

- an **opacity slider** to fade the overlay against the imagery underneath
- a **legend** — one swatch per class for a classification map, or a colour ramp with the value range for a regression map
- a **▾** to collapse it to just its title bar, and a **✕** to dismiss it

Drag the widget by its title bar to move it anywhere. Each green map area you drew gets its own overlay; the widget controls all of them at once. Starting another **Create Map** run, clearing the uploaded shapefiles, or leaving Validation mode removes the previews.

The preview is a **downsampled image reprojected to lat/lon**, not the map data itself — colours and edges are approximate, and it's not georeferenced for measurement. The GeoTIFF is still the authoritative output. (The preview needs a compute server running **tee-compute v1.8.2 or newer**; against an older server, map generation is unchanged and no preview appears.)

#### Choosing a projection for figures

For a figure, a scale bar, or any area/distance measurement, **use the GeoTIFF exactly as TEE writes it** — in the native UTM zone of the source embeddings (`EPSG:326xx` in the northern hemisphere, `EPSG:327xx` in the southern; the exact code is in the file's CRS, visible with `gdalinfo` or `src.crs`). Over the extent of a single map, UTM preserves shape, is within a fraction of a percent of equal-area, and has its axes in metres, so anything you measure off it is correct. Do **not** make figures from an `EPSG:4326` version of the file (see below).

**Why the UTM map can look "not squared" (a rotated block with empty corners).** You draw the map area in latitude/longitude, but UTM axes point true north and true east in metres, and a lat/lon rectangle is not aligned to those axes. So the data sits as a slightly rotated quadrilateral inside the raster's rectangular bounding box, with no-data (transparent / `0` / `NaN`) filling the corners. That is the map being placed **correctly** — not a stitching bug. For the final figure, clip or mask the layer to its data extent (in QGIS: right-click the layer → *Export* → *Save As…* with a clipping extent or mask layer).

**Why `EPSG:4326` looks "squashed".** `EPSG:4326` is not a projection — it just plots longitude and latitude on equal-length axes. Away from the equator a degree of longitude covers less ground than a degree of latitude, by a factor of about cos(latitude) — roughly **0.68 at Austria's ~47° N** — so the map is stretched vertically and compressed horizontally. It is fine as a quick web-overlay CRS (that is all the [map preview](#map-preview) uses it for) but wrong for a figure or any measurement.

**If you need one projection across several maps** (different UTM zones, or a country-wide figure), reproject **once, as the last step, from the UTM GeoTIFF** — never from a 4326 copy — to a national grid or an equal-area CRS (for Europe, ETRS89-LAEA `EPSG:3035`). Use **nearest-neighbour** resampling so class IDs are not blended into meaningless in-between values.

### Mapping a Different Year (Cross-Year Inference)

By default, **Map year** is set to "Same as training year" — the map uses whichever year you trained the model on. Set it to a *different* year to run the trained model as pure inference against that year's embeddings instead, without retraining anything.

![Map year selector, set to a different year than training](images/validation_map_year.png)

This answers a different question than [Train/Test Years](#train-test-years-optional) above. That feature *scores* a classifier against held-out ground truth from a different year, at the same labelled points — an evaluation exercise, producing an F1/R² number. Cross-year mapping doesn't score anything: there's no ground truth involved for the map year at all, just a trained model applied to a new year's embeddings across a whole area, producing an actual map.

**The use case this is for:** train a classifier on this year's data (e.g. 2025) to identify land-use classes, then apply it to a past year's embeddings (e.g. 2018) to see whether the area covered by those classes has changed over time — path erosion, solar panel installations, deforestation, and similar change-detection questions where you want "classify with today's best model, but look backward or forward in time."

**How to use it:**
1. Train and validate a model as normal (Run Evaluation), on whichever year has your best/most relevant labels
2. Draw your green **Map area** rectangles as usual
3. Set **Map year** to the year you want to see mapped
4. Click **Create Map** — the status line will show "Trained 2025 — predicting 2018 embeddings..." while it runs, and the downloaded GeoTIFF's `train_year`/`map_year` tags record which is which

> **Interpret with care.** The same habitat can look different in the satellite embeddings from year to year (seasonal timing, weather, sensor changes), so a class boundary that shifts between the training year's map and a cross-year map isn't automatically "real" change — it could be embedding drift instead. Still useful, but the same caveat applies as any classifier applied outside the conditions it was validated under.

**Opening the GeoTIFF in Python:**

```python
import rasterio
with rasterio.open("map_1.tif") as src:
    data = src.read(1)         # (H, W) array of class IDs
    tags = src.tags()          # {'class_1': 'Grassland', 'class_2': 'Urban', ...}
    nodata = src.nodata        # 0
    crs = src.crs              # e.g., EPSG:32630
    transform = src.transform  # affine geotransform for georeferencing
```

### Regression

If the field you select contains continuous numeric values (e.g., biomass, carbon, canopy height) rather than class names, TEE automatically switches to **regression mode** (or you can [force it](#task-type-classification-vs-regression) for a coarsely-binned field). Instead of F1 scores and confusion matrices, it shows **R²** (how much variance is explained), **RMSE** (root mean squared error), and **MAE** (mean absolute error).

**Which models support regression:** k-NN, Random Forest, XGBoost, MLP and Spatial MLP each have a regression version. **Deep MLP does not**: it is classification-only, so a regression run skips it with a status message ("Deep MLP skipped — it is classification-only…"), and Create Map rejects it for a regression field.

The metrics table also has an **Outside range** column: the share of test predictions that fell beyond the span of the training targets. Random forest and k-NN can't produce values outside that span (they average stored targets); MLP and XGBoost can, and a high percentage here is a sign the model is extrapolating into territory your ground truth never covered. The evaluation scores themselves are left unclamped — only [Create Map](#create-map-geotiff-generation) clamps its raster.

Below the metrics table, a **predicted-vs-actual scatter plot** shows each model's predictions against the true values, with a dashed *y = x* line marking perfect prediction — points hugging that line indicate an accurate model, while a fan spreading away from it shows where the model struggles. A **PNG** button saves the scatter as an image; a **CSV** button saves the raw predicted-vs-actual points (or, when no scatter was captured, the metrics table). K-fold regression runs also produce a scatter: since every sampled point is a held-out test point in exactly one fold, the k-fold scatter pools the whole sample (subsampled for display), so it is a more complete picture than the single held-out split a learning-curve run plots.

### Config Files

You can save and restore your evaluation settings using config files:

- **Generate Config** — downloads a JSON file capturing your current settings: every selected model and its parameters (including Spatial MLP and U-Net, under a `spatial_models` key), the evaluation method (learning curve or k-fold, plus the fold count), task type, year, sampling, random seed, and bounding boxes
- **Upload Config** — loads a previously saved config file and restores all of those controls

This is useful for reproducibility (re-running the same evaluation later, seed and all) or for running evaluations from the command line.

### CLI for Headless Evaluation

If you want to run evaluations without opening a browser — for example, on a remote server over SSH, or as part of a batch processing pipeline — you can use the command-line interface. This requires a config file (which you can generate from the web UI using **Generate Config**, or write by hand).

```bash
# Run a full evaluation and save results to a file
python scripts/tee_evaluate.py --config eval_config.json > results.json

# Preview what would happen without actually running
# (shows dataset stats, class counts, estimated size)
python scripts/tee_evaluate.py --config eval_config.json --dry-run
```

`scripts/tee_evaluate.py` runs **k-fold cross-validation** (not the learning curve). The config file carries the settings that matter for a reproducible headless run: `"seed"` (default 42) and `"kfold"` (number of folds, default 5) — both are written by **Generate Config**, so a config saved from the web UI reproduces the same numbers on the command line. Task type is auto-detected from the field unless the config's `fields[].type` forces it.

The command-line runner is **pixel models only** (k-NN, RF, XGBoost, MLP). Spatial MLP k-fold is available in the web Validation panel — which fetches the tile crops the neighbourhood features need — but not from `tee_evaluate.py`; the `spatial_models` key in a saved config is ignored by the CLI.

The output file (`results.json`) contains one JSON object per line — each line is a progress event or a result. You can open it in a text editor, or load it in Python:

```python
import json

# Read all results
with open("results.json") as f:
    events = [json.loads(line) for line in f]

# Find the final aggregate result
aggregate = [e for e in events if e.get("type") == "aggregate"]
print(aggregate)
```

Progress messages (like "downloading tile 3 of 40") are printed separately and won't appear in your results file.

---

## Postcard

A small, separate feature for turning any patch of Earth into a
downloadable image — no account, and nothing is saved on the server.

**How to use it:**

1. Open `/postcard.html` directly, click **Postcard** on the opening
   choice screen, or use the 🌍 **Postcard** link in the Viewport
   Manager's header
2. Search for a city or place, or click the map — a 10km × 6km frame
   follows your cursor and locks in when you click. Click elsewhere to
   reposition it, the same way you'd position a new viewport
3. Click **Generate Postcard**. This fetches a year (2024) of Tessera
   embeddings for that area and renders them as an image — usually 10–30
   seconds, occasionally a minute or two for a location nobody has
   requested before. There's no cancel button; the request finishes (or
   times out) on its own, and the Generate button re-enables when it does
4. Download the result — a 1000×600 pixel JPEG, real Tessera data at
   native 10m/pixel resolution, not upscaled

**What you're actually looking at:** the first 3 of the embedding's 128
dimensions, mapped directly to red/green/blue and contrast-stretched —
the same technique TEE's own satellite-style map tiles use. It's not a
literal photo; it's a visualisation of what a machine learning model
"sees" when it looks at that patch of land, which is why colours can look
striking or unusual rather than naturalistic.

**Why it can be slow, and why retrying helps:** the first request for a
brand-new location has to fetch and process real satellite data. This is
usually quick, but a large or busy area can occasionally exceed the
timeout. If it does, just try again — the server keeps working even after
your browser gives up waiting, and caches the result, so a retry is
usually much faster.

---

## Data Privacy

| Activity | Where it runs | What the hosted server sees |
|----------|--------------|---------------------------|
| Similarity search | Your browser | Nothing — all computation is local |
| Labelling (manual and auto) | Your browser | Nothing |
| ML evaluation | Your compute server | Nothing — shapefiles stay on your machine |
| Trained models | Your compute server | Nothing |
| Label sharing | Hosted server | Only the data you explicitly choose to share |
| Map tiles and satellite imagery | Hosted server | Standard tile requests (location + zoom level) |

> **Your ground-truth shapefiles and evaluation results never leave your machine.** The hosted server has no access to your field survey data, trained models, or evaluation outputs.

---

## Reference

### Mouse Controls

| Action | How |
|--------|-----|
| Pan the map | Click and drag |
| Zoom in/out | Scroll wheel, or click the +/- buttons |
| Place a crosshair marker | Single-click on the map |
| Find similar pixels | Double-click on the map |
| Drop a label pin (Labelling mode) | Ctrl+click (Cmd+click on Mac) |
| Start drawing a polygon (Labelling mode) | Ctrl+double-click, then click to place vertices |
| Cancel polygon drawing | Press Escape |
| Rotate the PCA/UMAP plot | Right-click and drag |

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| Escape | Cancel the current polygon drawing (Labelling mode); leave spatial-split rectangle drawing and restore panning (Validation mode) |
| Ctrl+click | Drop a pin at the clicked location (Labelling mode) |
| Ctrl+double-click | Begin drawing a polygon (Labelling mode) |

### Tips

- **Viewport processing** takes a few minutes per year. You'll see a progress indicator while it runs.
- **Storage**: each viewport uses about 50–200MB of server storage per year, depending on the area.
- **Privacy**: similarity search and labelling run entirely in your browser. Evaluation runs on your compute server. Neither sends your data to the hosted TEE server.
- **Exported labels** are automatically vectorised as polygons — compact files that can be re-imported or opened in QGIS.
- **First evaluation run** for a new shapefile downloads embedding tiles from GeoTessera, which can take several minutes for large areas. The tiles are cached, so subsequent runs with the same shapefile, field, and year start much faster.
- **Year coverage**: not all years have satellite coverage everywhere. If you get "no tiles found" errors, try year **2025** which has the widest coverage.
- **Community**: join the TEE discussion channel at [eeg.zulipchat.com](https://eeg.zulipchat.com) for help, feedback, and announcements.
