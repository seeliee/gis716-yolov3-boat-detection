# High-Resolution Satellite Imagery for Identifying Recreational Small Boat Mobility Within Estuaries
## For GIS 716 / CSC 716: Geospatial Artificial Intelligence
This is the project repository for YOLOv3 boat detection.

### Data Structure
- `geotiff_slicer.ipynb`: Jupyter Notebook containing all scripts used in this project. This includes:
  - Stretching band values.
  - Applying cloud masks.
  - Slicing GeoTIFFs into PNGs for detection.
  - Writing PNG tilepaths to `dataset.txt` for detection.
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
