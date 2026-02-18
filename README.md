# Project Overview: DGPS Basemap Construction & HMM Map-Matching

This repository contains a specialized workflow for high-precision geospatial analysis, specifically designed for **real-time traffic congestion monitoring for the Chennai Police**. The project is divided into two primary phases: building a centimetre-level accurate **Basemap** from DGPS data and executing an **HMM-based Map-Matching (MM)** algorithm to align noisy vehicle GPS trajectories to that map.

---

## 📂 Folder Structure

| File | Purpose |
| --- | --- |
| `Base map using DGPS Script.ipynb` | **Phase 1:** Converts raw DGPS Excel/CSV data into a structured topological network (Nodes & Edges). |
| `1)MM_Topological algo.ipynb` | **Phase 2 (Basic):** A simple "Nearest-Edge" snapping algorithm. |
| `2)MM_weight_DGPS.ipynb` | **Phase 2 (Intermediate):** Map-matching using weighted scores (Distance + Heading). |
| `3)MM_HMM_For_DGPS.ipynb` | **Phase 2 (Advanced):** Commercial-grade Hidden Markov Model (HMM) using the Viterbi algorithm. |
| `Animation of GPS Coordinates.ipynb` | **Visualization:** Generates interactive, animated HTML maps using Folium. |

---

## Phase 1: Basemap Building (The Foundation)

Before map-matching can occur, you must have a high-precision road network. This project uses **Differential Global Positioning System (DGPS)** data for superior accuracy.

### 1. Data Requirements & Preprocessing

Your raw DGPS data (e.g., `DGPS_path_Coordinates.xlsx`) must contain:

* **Latitude & Longitude:** Decimal coordinates.
* **ID:** An integer column indicating the chronological driving order (essential for line string construction).
* **Optional:** Elevation (`ELE`) and local coordinates (`N_Y`, `E_X`).

### 2. The Conversion Process

Using the `Base map using DGPS Script.ipynb`, the following steps occur:

1. **Point Generation:** Raw coordinates are converted into a `GeoDataFrame` (EPSG:4326).
2. **Ordered LineString:** Points are sorted by `ID` and connected to form a continuous driving route.
3. **Topological Decomposition:** The route is broken down into **Nodes** (unique junctions/points) and **Edges** (the road segments between nodes).
4. **Feature Engineering:** The script automatically calculates the **Metric Length** (using EPSG:3857) and the **Compass Bearing** for every segment.

**Output Files:** `dgps_points.shp`, `dgps_route.shp`, `dgps_nodes.shp`, and `dgps_edges.shp`.

---

## Phase 2: Map-Matching Algorithms

Once the basemap is ready, noisy GPS data from standard vehicle trackers can be "matched" to the DGPS road segments.

### 1) Basic Topological Snapping

`1)MM_Topological algo.ipynb` simply finds the closest DGPS edge for every GPS point and "snaps" it there.

* **Best for:** Very clean GPS data with low noise.
* **Weakness:** It can cause "jumping" between parallel roads because it ignores the vehicle's history.

### 2) Weighted Emission Matching

`2)MM_weight_DGPS.ipynb` improves on snapping by calculating a **Composite Emission Score**.

* It looks at both the **Distance** to the road and the **Heading Agreement** (does the car's direction match the road's bearing?).
* **Weighting:** Defaults to 60% Distance and 40% Heading.

### 3) HMM (The "Commercial-Grade" Choice) ⭐

`3)MM_HMM_For_DGPS.ipynb` is the most robust algorithm. Instead of matching point-by-point, it treats the entire trip as a sequence in a **Hidden Markov Model**.

* **Trellis Graph:** For every GPS point, it finds all road candidates within a `SEARCH_RADIUS` (e.g., 50m) and builds a web of possible paths.
* **Emission Probability:** How likely a point belongs to a road based on a Gaussian distribution of distance.
* **Transition Probability:** How likely the vehicle moved from Road A to Road B. It gives a high probability (0.9) if the roads are physically connected in your DGPS network and low (1e-6) if they are not.
* **Viterbi Solution:** It uses the `networkx` shortest path logic to find the single most logical sequence through the entire "Trellis," effectively filtering out GPS drifts and impossible maneuvers.

---

## Outputs & Visualization

### Algorithm Outputs

All algorithms result in a CSV (e.g., `final_hmm_commercial_grade.csv`) containing:

* Original GPS Coordinates.
* **Matched Latitude/Longitude:** The "cleaned" coordinates snapped to the DGPS road.
* **Matched Segment ID:** The exact ID from your basemap, allowing you to link traffic data to specific road segments.

### Interactive Animation

Use `Animation of GPS Coordinates.ipynb` to verify your results.

* **Tool:** Folium & TimestampedGeoJson.
* **Function:** It generates an interactive HTML file where you can press "Play" to see the vehicle move along the matched path in real-time.
* **Pre-processing:** The script automatically handles and drops `NaN` values to prevent map rendering errors.

---

## Getting Started

1. Run `Base map using DGPS Script.ipynb` with your DGPS Excel file to generate the `.shp` files.
2. Put your noisy vehicle GPS CSV in the folder.
3. Run `3)MM_HMM_For_DGPS.ipynb` for the best matching results.
4. Visualize the output using `Animation of GPS Coordinates.ipynb`.
