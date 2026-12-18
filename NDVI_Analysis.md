Go to ArcGIS and under add data import the Bands B02, B03, B04, and B08.

Verify the 26-hectare grove boundary
Clip the satellite imagery to the 1-km buffer surrounding the sacred grove to restrict the analysis to the defined study area:
Analysis → Tools → Erase
Input Features: 1-km buffer
Erase Features: Shivbari grove boundary
Output: Surrounding_Zone
<img width="1134" height="237" alt="Screenshot 2026-11-16 213203" src="https://github.com/user-attachments/assets/e4212768-5a61-43fb-97cd-8b5ff94213db" />

We need to do NDVI analysis and LULC Chnage analysis only withing the 1000m buffer therefore in the next step we will Clip the satellite imagery-
Go to analysis->tools->clip raster
<img width="1182" height="821" alt="Screenshot 2026-11-23 105039" src="https://github.com/user-attachments/assets/4b84b46b-dfd7-48a1-b42d-6d6159c006aa" />
Follow this step for other bands as well.

NDVI subsequently calculated to examine the spatial variation in vegetation greenness. Now calculate NDVI: Go to analaysis->tools->Raster calculation
(The Normalized Difference Vegetation Index (NDVI) was calculated using the following equation:
NDVI = (NIR − Red) / (NIR + Red)

Where:
NIR represents Band 8 (Near Infrared).)
Red represents Band 4 (Red).

<img width="1061" height="805" alt="Screenshot 2026-11-23 113934" src="https://github.com/user-attachments/assets/e2a8c42d-23e8-4699-8a19-6e3a6bcf31e0" />
Change the NDVI colour scheme:
In Contents, right-click RasterC_1.-Select Symbology-Keep Primary Symbology as Stretch-Find the Color scheme dropdown-Select a colour ramp that progresses from brown/yellow to green
Figure: NDVI distribution across Shivbari Sacred Grove and its surrounding 1-km landscape, derived from Sentinel-2 imagery acquired on 12 February 2017.
<img width="1034" height="673" alt="Screenshot 2026-11-25 174650" src="https://github.com/user-attachments/assets/b8d908b4-95d9-4fd2-9788-92ddc683ae8a" />

Map Interpretation:
The NDVI output indicates spatial variations in vegetation greenness across the sacred grove and its surrounding landscape.
The sacred grove boundary exhibits predominantly green and yellow-green pixels, while the surrounding landscape displays a more heterogeneous pattern, with patches of varying NDVI values.
The calculated NDVI values range from approximately -0.010 to 0.640. These variations provide an initial indication of differences in vegetation greenness and surface characteristics across the study area.

Relevance to the Study:
This analysis establishes a baseline for assessing vegetation conditions within Shivbari Sacred Grove in relation to its surrounding industrialising landscape, where 16 industrial units have been identified within a 1-km radius.
The 2017 NDVI assessment will serve as a reference for comparison with 2026 Sentinel-2 imagery to investigate changes in vegetation greenness over time.
Repeat the process for 2026
<img width="1015" height="680" alt="Screenshot 2026-11-25 172644" src="https://github.com/user-attachments/assets/0b87721a-504d-464d-a5de-9ed353b71d35" />

**Alternative for calculating NDVI:**
On the ArcGIS Pro ribbon, click the Map tab, Add data and add all 4 bands
Go to tools click Clip Raster
Then go to tools and click on composite and select all the clipped bands and create composite.

Export the composite raster dataset to GeoTIFF (.tif) format to materialize all bands into a single multi-band file. Once exported, open Layer Properties > Source > Band Metadata to verify that each band has been assigned a sequential, unique Source Band Index (1–4). These indexed values are required to accurately map the Red and Near-Infrared (NIR) bands when computing the Normalized Difference Vegetation Index (NDVI) via ArcGIS Pro Raster Functions.

On the ArcGIS Pro ribbon, click the Imagery tab. In the Analysis group, click Raster Functions.
In the Raster Functions pane, click NDVI.
<img width="948" height="523" alt="Screenshot 2026-12-18 113825" src="https://github.com/user-attachments/assets/727e1411-64e5-4f0e-b671-ce9d331ba3b7" />

Select the red spectral band number (1) identified in this step for Visible Band ID
Select the near infrared spectral band number (4) identified in this step for Infrared Band ID and create new layer.

## Multi-Temporal NDVI Change Analysis (2017–2026)

This section documents the visual and min–max comparison of Normalized Difference Vegetation Index (NDVI) rasters for the sacred grove study area between **2017** and **2026** in ArcGIS Pro.

### Datasets Compared
- **2017:** `NDVI_T43SER_2017021_Compo.tif` (range: `-0.0211626` to `0.634927`)
<img width="4961" height="3496" alt="NDVI Map Feb 2017" src="https://github.com/user-attachments/assets/fabf8d0a-c947-4bf3-962b-f4dc22be826e" />

- **2026:** `NDVI_T43SER_2026021_Compo.tif` (range: `-0.00504626` to `0.692162`)
  <img width="4961" height="3496" alt="NDVI Map Feb 2026" src="https://github.com/user-attachments/assets/eb1000f3-3e3a-4b3a-abd3-288c6e539ae9" />



- **Reference Vectors:** Core sacred grove boundary (thick solid outline), inner buffer (thin solid ring), and outer buffer/extent

### Summary of Observed Changes

| Zone / Metric | 2017 (`NDVI_T43SER_2017021_Compo.tif`) | 2026 (`NDVI_T43SER_2026021_CompositeB.tif`) | Interpretation |
| :--- | :--- | :--- | :--- |
| **Min NDVI** | `-0.0211626` | `-0.00504626` | Slightly higher lower bound (+0.0161)[cite: 1, 2] |
| **Max NDVI** | `0.634927` | `0.692162` | Higher peak values (+0.0572)[cite: 1, 2] |
| **Core Grove** | Mostly uniform yellow / pale lime-yellow | Yellow with minor warmer (orange) mottling | Broadly stable interior canopy relative to surroundings[cite: 1, 2] |
| **Inner & Outer Buffers** | Cyan/east dominance; orange/red mainly south–southwest | Stronger contrast: deeper blue/purple pockets east–southeast and expanded orange/red clusters south, west, and northwest | Greater landscape polarization (vegetation vigor vs. low-NDVI/exposed/hydrologic features)[cite: 1, 2] |

### Key Observations
1. **Core Stability vs. Matrix Dynamics:** The most visible shifts occur outside the thick core boundary, indicating that buffer and surrounding land-cover/phenological dynamics are more variable than the interior polygon[cite: 1, 2].
2. **Color-Ramp Caveat:** Both layers use a stretch in which warmer colors (orange/red) correspond to higher NDVI values and cooler colors (cyan/blue/purple) correspond to lower or near-zero/negative values[cite: 1, 2]. Always cite the raster min–max range alongside figure captions.
3. **Export & Band-Index Note:** Exporting multi-band composites to GeoTIFF (`T43SER_2026021_CompositeB.tif` in `C:\Projects\Sacred_Grove_Analysis\`) preserves distinct source band indices for downstream raster-function NDVI calculations, unlike file-geodatabase composites (`T43SER_2026021_CompositeBand2`) that can display `1` across bands in the UI[cite: 1].

### Limitations & Recommended Quantitative Follow-Up
- **Stretch & Radiometry:** Independent min–max stretches do not prove real greening on their own; radiometric normalization, cloud/shadow QA, and exact acquisition-date checks are required.
- **Next Reproducible Steps:**
  1. Compute `ΔNDVI = NDVI_2026 - NDVI_2017` using aligned cells, CRS, and snap raster.
  2. Run **Zonal Statistics as Table** (`MEAN`, `STD`, `MIN`, `MAX`) for the core, inner buffer, and outer buffer.
  3. Re-render both maps with identical classification breaks and a diverging `ΔNDVI` map before finalizing release figures.
