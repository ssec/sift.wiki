Reproject AHI Recipe
====================

DEPRECATED: This processing is no longer needed or supported in current versions of SIFT.


Currently CSPOV requires data files to be preprocessed in to mercator projected geotiff files. This processing has two main steps, but both can be easily called with the following command:

    py/cspov/project/project_time_step.sh in_dir out_dir

This script requires a python 3 environment with the GDAL python library, netcdf4-python library, and GDAL binary executables installed. This script will create 2 geotiffs for each AHI NetCDF file in `in_dir`. The first geotiff created (1-3 seconds of execution) will have the original NetCDF file's name, but with a ".tif" extension instead of ".nc". The second geotiff (45-50 seconds of execution) will have a "merc.tif" suffix and is the final output to be used by the CSPOV GUI.

The individual steps performed by this script are described below.

Create AHI Geostationary Geotiff
--------------------------------

The following command will create a geotiff from the data in an AHI NetCDF file. No remapping is required to put the data into the geotiff as the AHI view can be represented as a simple PROJ.4 projection. The script is compatible with python 3 and requires the GDAL and netcdf4-python libraries to be installed. It takes about 1-3 seconds for the following to complete on a modern computer even over a network file system:

    python py/cspov/project/ahi2gtiff.py HS_H08_20150714_0330_B01_FLDK_R20.nc
    # creates HS_H08_20150714_0330_B01_FLDK_R20.tif

Remap AHI Geotiff to Mercator
-----------------------------

The following command uses the GDAL `gdalwarp` command to remap the geostationary geotiffs to a global mercator geotiff. The command takes about 45-50 seconds to complete over a network file system:

    gdalwarp -t_srs "+proj=merc +datum=WGS84 +ellps=WGS84" -ts 8192 4096 -te_srs "+proj=latlong +datum=WGS84 +ellps=WGS84" -te -180 -80 180 80 HS_H08_20150714_0330_B02_FLDK_R20{,.merc}.tif
    # creates HS_H08_20150714_0330_B01_FLDK_R20.merc.tif

Reading Geotiffs with GDAL
--------------------------

    import gdal
    g = gdal.Open("HS_H08_20150714_0330_B02_FLDK_R20.merc.tif")
    # for single banded geotiffs:
    data = g.GetRasterBand(1).ReadAsArray()