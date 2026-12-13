# Source datasets

The providers below distribute the inputs. Follow their access conditions and citation requirements. Use the station and segment identifiers in [data/splits](../data/splits/) to identify the records used in the station experiments.

| Dataset | Role | Access and collection identifiers |
| --- | --- | --- |
| International Soil Moisture Network (ISMN) | In situ surface and root-zone records for station training and evaluation | [ISMN data viewer and download portal](https://ismn.earth/en/dataviewer/) |
| SMAP Level 4 soil moisture, version 8 | Gridded surface input, annual grid initialization, and root-zone reference. The profile-matched benchmark also uses collocated surface wetness as an input. | [NASA Earthdata / NSIDC, SPL4SMGP v008](https://doi.org/10.5067/T5RUATAQREF8). [Earth Engine collection NASA/SMAP/SPL4SMGP/008](https://developers.google.com/earth-engine/datasets/catalog/NASA_SMAP_SPL4SMGP_008) |
| ERA5-Land | Meteorological drivers, climatological descriptors and, in the profile-matched benchmark, a soil-water comparison | [Daily aggregates](https://developers.google.com/earth-engine/datasets/catalog/ECMWF_ERA5_LAND_DAILY_AGGR), [monthly aggregates](https://developers.google.com/earth-engine/datasets/catalog/ECMWF_ERA5_LAND_MONTHLY_AGGR), [Copernicus Climate Data Store](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land) |
| GLDAS Noah 2.1 | Soil-water comparison at the depth-matched benchmark stations | [Earth Engine collection NASA/GLDAS/V021/NOAH/G025/T3H](https://developers.google.com/earth-engine/datasets/catalog/NASA_GLDAS_V021_NOAH_G025_T3H) |
| MODIS | Vegetation descriptors and station driver inputs | [MOD13A2.061 NDVI](https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MOD13A2), [MOD15A2H.061 LAI and FPAR](https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MOD15A2H) |
| MERIT Hydro | Terrain and hydrological descriptors | [MERIT/Hydro/v1_0_1](https://developers.google.com/earth-engine/datasets/catalog/MERIT_Hydro_v1_0_1) |
| OpenLandMap | Soil descriptors and inputs to the hydraulic priors | [Sand](https://developers.google.com/earth-engine/datasets/catalog/OpenLandMap_SOL_SOL_SAND-WFRACTION_USDA-3A1A1A_M_v02), [clay](https://developers.google.com/earth-engine/datasets/catalog/OpenLandMap_SOL_SOL_CLAY-WFRACTION_USDA-3A1A1A_M_v02), [organic carbon](https://developers.google.com/earth-engine/datasets/catalog/OpenLandMap_SOL_SOL_ORGANIC-CARBON_USDA-6A1C_M_v02), [bulk density](https://developers.google.com/earth-engine/datasets/catalog/OpenLandMap_SOL_SOL_BULKDENS-FINEEARTH_USDA-4A1H_M_v02) |
| WorldClim | Temperature and precipitation climatology descriptors | [WORLDCLIM/V1/BIO](https://developers.google.com/earth-engine/datasets/catalog/WORLDCLIM_V1_BIO) |
| CHIRPS | Optional precipitation companion in the station extraction workflow | [UCSB-CHG/CHIRPS/DAILY](https://developers.google.com/earth-engine/datasets/catalog/UCSB-CHG_CHIRPS_DAILY) |

The repository does not mirror the third-party data files. Earth Engine export scripts require the user's own Earth Engine project and access. The gridded scripts use the wetness bands rather than volumetric moisture for SMAP L4. Station targets and model error metrics are expressed on the dimensionless relative-saturation scale.
