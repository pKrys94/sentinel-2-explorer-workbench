# Data sources and technical references

- Copernicus Data Space Ecosystem: https://dataspace.copernicus.eu/
- CDSE STAC API documentation: https://documentation.dataspace.copernicus.eu/APIs/STAC.html
- CDSE STAC v1 endpoint: https://stac.dataspace.copernicus.eu/v1/
- Sentinel-2 L2A queryables: https://stac.dataspace.copernicus.eu/v1/collections/sentinel-2-l2a/queryables
- CDSE openEO Python client documentation: https://documentation.dataspace.copernicus.eu/APIs/openEO/Python_Client/Python.html
- CDSE openEO getting started: https://documentation.dataspace.copernicus.eu/APIs/openEO/openeo-community-examples/python/10_getting-started/getting-started.html
- Sentinel-2 mission user guides: https://sentinels.copernicus.eu/web/sentinel/user-guides/sentinel-2-msi
- ESA WorldCover data access and product documents: https://esa-worldcover.org/en/data-access

STAC is used for catalogue discovery; openEO is used for filtered cube retrieval and processing. The notebook checks live collection properties and backend metadata where possible. Sentinel-2 bands have different native resolutions, scene cloud cover is not AOI cloud cover, and output scale/grid conventions must be inspected before quantitative analysis.
