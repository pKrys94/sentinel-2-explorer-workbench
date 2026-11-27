# Sentinel-2 Explorer Workbench

A configurable, documented Jupyter workbench for finding Sentinel-2 scenes, retrieving a focused subset through the Copernicus Data Space Ecosystem (CDSE), and exploring the resulting imagery. It is designed for students and analysts who want a transparent starting point they can adapt to another place or month.

![Workbench workflow overview](assets/workflow-overview.svg)

![Illustrative analysis views](assets/analysis-views.svg)

*The graphics above are schematic. Maps and values are generated from the AOI and acquisitions you select.*

## What you can do

- Define a study area with a WGS84 bounding box or GeoJSON polygon.
- Search the CDSE STAC catalogue by area, date and scene-level cloud cover.
- Inspect acquisitions and choose a candidate date.
- Retrieve selected bands through CDSE openEO as a GeoTIFF, temporal median or NetCDF time series.
- Reopen stored rasters, inspect metadata and value ranges, plot bands and RGB composites, and create histograms.
- Explore NDVI, NDWI, MNDWI, NDBI, NDRE, EVI and NBR; threshold/Otsu masks and morphology; KMeans; user-labeled Random Forest; and aligned two-period differences.
- Export derived rasters and save a processing-provenance record.

The openEO output is a selected, spatially filtered processing result. It is not a full Sentinel-2 SAFE archive.

## Who this is for

This is an educational and exploratory workbench for people learning or prototyping Sentinel-2 workflows. It favors visible assumptions and small, inspectable steps. It is not a validated land-cover mapping product or a substitute for a project-specific accuracy assessment.

## Quick start on Windows

Use Conda/Miniforge and the conda-forge packages in environment.yml. This environment targets Python 3.12 and the NumPy 2 geospatial stack. Avoid mixing pip-installed GDAL/Rasterio packages into the Conda environment.

From Anaconda Prompt or Miniforge Prompt, in this repository folder:

~~~cmd
conda env create --file environment.yml
conda activate sentinel2-workbench
set "PATH=%CONDA_PREFIX%;%CONDA_PREFIX%\Scripts;%CONDA_PREFIX%\Library\bin;%CONDA_PREFIX%\Library\usr\bin;%CONDA_PREFIX%\Library\mingw-w64\bin;%SystemRoot%\System32;%SystemRoot%;%SystemRoot%\System32\Wbem"
set "PROJ_DATA=%CONDA_PREFIX%\Library\share\proj"
set "PROJ_LIB=%PROJ_DATA%"
python -m ipykernel install --user --name sentinel2-workbench --display-name "Python (sentinel2-workbench)"
jupyter lab
~~~

Launch Jupyter from this same prompt so its kernel inherits the environment's GDAL/PROJ DLL paths. If you already registered the kernel, skip the kernel-registration line. In Jupyter, select **Python (sentinel2-workbench)**.

A pip dependency list is also provided in requirements.txt, but the Conda file is the recommended Windows setup because it resolves native GIS libraries together.

## First run

1. Open Sentinel2_Explorer_Workbench.ipynb and run cells from the top through the AOI section.
2. Edit the central CONFIG block: AOI, date range, cloud limit and selected bands.
3. Inspect the STAC search results and select an acquisition. STAC is catalogue discovery; openEO handles selected-band retrieval.
4. Sign in to CDSE through browser-based OIDC authentication when prompted. Credentials are not written into the notebook.
5. Start with a small AOI and a few bands. Downloads go under data/; derived products and figures go under outputs/.
6. After downloading once, set LOCAL_RASTER to an existing GeoTIFF and rerun inspection or analysis cells without requesting the data again.

The defaults are a small Stockholm example and a historical date window; change them to match your study.

## Analysis notes

- Normalized-difference indices require compatible band scaling and aligned grids. EVI is skipped until you confirm the reflectance scale and explicitly enable it.
- Scene cloud cover is a product-level estimate; it does not guarantee a cloud-free AOI.
- SCL is categorical. The workbench exposes it for inspection but does not silently apply a cloud mask.
- Random Forest labels must come from you. Accuracy metrics appear only when you supply independent validation labels.
- Temporal differences require matching CRS, transform, dimensions and band order. A difference map alone does not prove land-cover change.
- Classification and segmentation tools are exploratory; choose labels, thresholds and validation appropriate to your question.

More technical detail and official references are in DATA_SOURCES.md. The MIT License applies to the repository code and documentation, not to downloaded satellite data. Cite and follow the terms of each data source; see DATA_SOURCES.md. The project uses the MIT License; see LICENSE.
