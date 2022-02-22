Welcome to the SaiGon-Penisula wiki!

# STRUCTURE OF DATA FOLDER

#### The Data folder includes all data needed for the SGP project. Some terms we will use for this project:
- Model area: trips outside this area are not modeled
- Non-interactive area: the user cannot manipulate any symmetries in this area
- Interactive area: the user can manipulate land uses, building symmetries, and mobility modes

There are 3 groups of data types: gis, json, and 3D (detail in Table below).

| Folder | Sub-folder | Note                           | Preview  |
| :------------- | :-------------- | :------------------------------| :-------------------------|
| [GIS](https://github.com/csl-hcmc/SaiGon-Penisula/tree/main/DATA/GIS)      | [landuse](https://github.com/csl-hcmc/SaiGon-Penisula/tree/main/DATA/GIS/landuse)   | This folder has tow shapefiles land use for the interactive area and the non-interactive area. Each shapefile includes 5 fields: <br/> (1)**TypeCode** - Classification code of land use function, <br/> (2) **LandUseTyp** - land-use type, <br/> (3) **Storey** - Maximum number of storeys, <br/> (4) **Height** - Maximum height in the planning (meter), <br/> (5) **CSLLandtyp** - CSL Landuse type (See table [here](https://github.com/csl-hcmc/SaiGon-Penisula/blob/main/DATA/Table/Landtype.csv)) | <img src="https://github.com/csl-hcmc/SaiGon-Penisula/blob/main/DATA/GIS/landuse/LandUse_preview.png" width="400"> |
|  | [building](https://github.com/csl-hcmc/SaiGon-Penisula/tree/main/DATA/GIS/building) | This folder has 2 sub-folder building in different coordinate system: WGS84-LON/LAT, and WGS84-UTM  Each layer includes 8 fields: <br/> (1) **TypeCode**, <br/> (2) **LanUseTyp**, <br/> (3) **Storey**, <br/> (4) **Heigh**, <br/> (5) **CSLLandtyp**, <br/> (6) **B_Area** - Building footprint area (m2), <br/> (7) **BuildingTy** - Building type. This field has 4 types: NO [nomal], KD [the building’s podium], KT [the building’s tower], B [Bridge connecting two towers], <br/> (8) **S_Roof** - T: this building has the gable roof | <img src="https://github.com/csl-hcmc/SaiGon-Penisula/blob/main/DATA/GIS/building/WGS84-UTM/building_preview.png" width="300"> |
|  | [road_network](https://github.com/csl-hcmc/SaiGon-Penisula/tree/main/DATA/GIS/road_network) | This folder has two shapefiles road network for model area, and simulation. Each layer includes 6 fields: <br/> (1) **Name** - Road name, <br/> (2) **Start** - start point of road, <br/> (3) **End** - end point of road, <br/> (4) **Type** - Type of road: bridge, road, tunnel, <br/> (5) **District**, <br/> (6) **Roadwidth** |  <img src="https://github.com/csl-hcmc/SaiGon-Penisula/blob/main/DATA/GIS/road_network/shapefile/road_preview.png" width="300"> |
|  | [OD matrix](https://github.com/csl-hcmc/SaiGon-Penisula/tree/main/DATA/GIS/OD%20matrix) | This folder has 2 layers: OD matrix 2014 - ward to ward, and OD matrix 2018 - district to district | <img src="https://github.com/dangbuingochan/CSL_HCMC/blob/main/Data/GIS/OD_2014/OD2014.jpg?raw=true" width = "300"> <br/> OD 2014|
| | [POIs](https://github.com/csl-hcmc/SaiGon-Penisula/tree/main/DATA/GIS/POIs) | This folder covers 4 point layers: Education, Medical, GreeneryPark, Commercial_services. Each layer includes 3 fields: <br/> (1) **Address**, <br/> (2) **Type**, <br/> (3) **District** | | 
| | [building_price](https://github.com/csl-hcmc/SaiGon-Penisula/tree/main/DATA/GIS/building_price)| This folder has 2 layers, each layer includes 6 fields: <br/> (1) **TypeCode"", <br/> (2) **LandUseTyp**, <br/> (3) **CSLLandTyp**, <br/> (4) **BuildingTy**, <br/> (5) **Price** - Price of building (millions VNĐ/m2), <br/> (6) **Street** - Name of street. | |
| [json](https://github.com/csl-hcmc/SaiGon-Penisula/tree/main/DATA/json) |  | This folder has 2 json files for the landuse in interactive area, and non-interactive area. | |
| [3D](https://github.com/csl-hcmc/SaiGon-Penisula/tree/main/DATA/3D) |  | This folder has 2 fbx files in interactive area, and non-interactive area. | <img src="https://github.com/csl-hcmc/SaiGon-Penisula/blob/main/DATA/3D/Interact_preview.png" width ="300"> <br/> Interactive area |
