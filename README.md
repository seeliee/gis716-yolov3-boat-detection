# High-Resolution Satellite Imagery for Identifying Recreational Small Boat Mobility Within Estuaries

For GIS 716 / CSC 716: Geospatial Artificial Intelligence.

This is the project repository for YOLOv3 boat detection.

## Data Structure
### Provided Data
- `geotiff_slicer.ipynb`: Jupyter Notebook containing all scripts used in this project. This includes:
  - Stretching band values.
  - Applying cloud masks.
  - Slicing GeoTIFFs into PNGs for detection.
  - Writing PNG tile file paths to `dataset.txt` for detection.
  - Converting JSON pixel outputs (`dataset_result.json`) into a spatial product (`detections.gpkg`) for use in ArcGIS Pro.
- `dataset_result.json`: DarkNet YOLOv3 output. Contains all detections.
- `detections.gpkg`: Geopackage containing boat and boat wake detection data, created from `dataset_result.json`.
- `yolov3.gdb.zip`: Zipped geodatabase of all layers generated for this project within ArcGIS Pro. Includes detections, AIS tracks, boundary layers, coastal buffer, and intersections.
- `model-data.zip`: Contains all of the training and configuration files for the YOLOv3 model:
  - `dataset.txt`: Paths to all PNG tiles.
  - `detect.data`: Inference information.
  - `obj.data`: Training information.
  - `obj.names`: Class IDs.
  - `yolov3_boat.cfg`: Class configuration (boats and boat wakes).
 
### Data Not Provided
These files cannot be uploaded due to size limits (>25MB). See more information in **Additional Data Sources**.
- PlanetScope PNG tiles (930MB): available upon request. 
- `yolov3_boatv3_final.weights` (235MB): Model weights, provided below via Zenodo.
- ArcGIS Pro project file (8.6GB): available upon request.

### Software Used
- Python 3.13.5, with the following packages:
  - [GDAL 3.10.3](https://pypi.org/project/GDAL/)
  - [GeoPandas 1.2.1](https://pypi.org/project/geopandas/)
  - [Shapely 2.2.0](https://pypi.org/project/shapely/)
- VSCodium
- Visual Studio Code & CMake - to compile Darknet on Windows
- ArcGIS Pro Version 3.7.3 (Windows, CachyOS & Wine)

### Additional Data Sources
These are the links to some data source files not included in this repository, either because they are too big to upload, or do not belong to me and must be sourced.
- ArcGIS Hub U.S. State Boundaries: [https://hub.arcgis.com/datasets/TrainingServices::us-state-boundaries/about](https://hub.arcgis.com/datasets/TrainingServices::us-state-boundaries/about)
- Model weights & configuration (Zenodo): [https://zenodo.org/records/5780117](https://zenodo.org/records/6647299)
- Model configuration (GitHub): [https://github.com/swricci/small-boat-detector/tree/v1.0](https://github.com/swricci/small-boat-detector/tree/v1.0)
- Planet Labs PlanetScope Imagery Documentation: [https://docs.planet.com/data/imagery/planetscope/](https://docs.planet.com/data/imagery/planetscope/)
- YOLOv3: [github.com/AlexeyAB/darknet](github.com/AlexeyAB/darknet)

## Building Darknet for Windows/Linux
The [Darknet FAQ](https://www.ccoderun.ca/programming/darknet_faq/) provides detailed instructions on how to build Darknet/YOLOv3 for [Windows](https://www.ccoderun.ca/programming/darknet_faq/#how_to_build_on_windows) and [Linux](https://www.ccoderun.ca/programming/darknet_faq/#how_to_build_on_linux). Please follow the appropriate tutorial according to your operating system.

## Data Processing Steps
1. `geotiff_slicer.ipynb` takes GeoTIFF composites & cloud masks as file inputs (i.e., `geotiffs/raw/Backbay-NC-composite.tif`, `geotiffs/raw/Backbay-NC-composite_udm2.tif`)
2. `geotiff_slicer.ipynb` outputs RGB stretch values (`stretch.json`), GeoTIFF tiles (`geotiffs/inference-tiles/tile_{NUMBER}.tif`), PNG tiles (`/geotiffs/inference-png/tile_{NUMBER}.png`), and PNG tile file paths (`small-boat-detector/data/dataset.txt`).
3. PNG tiles (`/geotiffs/inference-png/tile_{NUMBER}.png`) and PNG tile file paths (`small-boat-detector/data/dataset.txt`) are input into the DarkNet script:
```
New-Item -ItemType Directory -Force results | Out-Null
Get-Content data/dataset.txt | ForEach-Object {
    $name = [System.IO.Path]::GetFileNameWithoutExtension($_)
    ..\darknet\build\Release\darknet.exe detector test data/detect.data yolov3_boat.cfg yolov3_boatv3_final.weights $_ -ext_output -dont_show -thresh 0.25 -out "results/$name.json"
} ```
