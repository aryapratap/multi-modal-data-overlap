# Multi-modal-data-overlap



Installation : Create a conda environment, activate it, and then run the following command in the anaconda shell :


conda install -c conda-forge gdal rasterio geopandas shapely pystac-client planetary-computer xarray rioxarray requests tqdm Jupyter spyder



This repository is a work in progress to download overlapping georeferenced data from various sources (Landsat 8 and Sentinel-2, Sentinel-1 etc.) for the input from planetary computers as of now. More sources will be fused. It will be beneficial for satellite companies to harmonize and create fusion based products over their data. The goal of this project is to create a global multi-modal open source dataset for new upcoming satellites so that they can calibrate, validate, create fusion products on the fly. The current version is alpha version, which is a very early release, but gradually it will automate this entire workflow, and will also add LLM based queries to fetch models from hugging face and generate analytics on top of it.



The arguments that have to be modified are : 



INPUT\_TIFF : Which will be a path to your input imagery (not directory, but image path)

USER\_DATETIME : Mention the date and time in (YYYY, MM, DD, HH, MM, SS)





