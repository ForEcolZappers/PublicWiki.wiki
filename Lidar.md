# Software

Software for dealing with lidar point clouds

## Point cloud viewers

[CloudCompare](https://www.danielgm.net/cc/) : A simple, intuitive tool for viewing point clouds. It has some basic data processing capabilities.

## R Packages

[lidR](https://github.com/Jean-Romain/lidR) : R package for airborne LiDAR data manipulation and visualization for forestry applications

## Python

[Laspy](https://pypi.org/project/laspy/) : Python library for reading, modifying and creating LAS LiDAR files.

## LAStools

[LAStools](https://rapidlasso.com/lastools/) is a set of efficient tools (.exe) for working with point cloud data. The group has a license available to group members upon request.

[LAStools](https://rapidlasso.com/lastools/)

[creating canopy height model](https://rapidlasso.com/2014/11/04/rasterizing-perfect-canopy-height-models-from-lidar/)

Tom Swinfield has developed r code for pitfree canopy height model implementation described [here](https://rapidlasso.com/2014/11/04/rasterizing-perfect-canopy-height-models-from-lidar/) - some versions of it are on the [group github](https://github.com/ForEcolZappers/PublicWiki/tree/master/lidar_scripts)
The more interesting tools for processing
lasview.exe and README is essentially a point cloud viewer.
lasground.exe and README and README
lasheight.exe and README.txt
lasclassify.exe and README
lascanopy.exe and README
lasoverlap.exe and README
lastrack.exe and README
lasgrid.exe and README
lascopy.exe and README
lasvoxel.exe and README
las2tin.exe and README
las2dem.exe and README
blast2dem.exe and README and video
las2iso.exe and README
blast2iso.exe and README
lastile.exe and README
lasoverage.exe and README

The more basic organisational tools:
lassort.exe and README
lasclip.exe and README
lasinfo.exe and README
lasdistance.exe and README
lasvalidate.exe and README
lasindex.exe and README and video
lasthin.exe and README
lasnoise.exe and README
las2las.exe and README
lasboundary.exe and README
lasduplicate.exe and README
lasmerge.exe and README.txt
lassplit.exe and README.txt
lasreturn.exe and README.txt
lasprecision.exe and README
laspublish.exe and README
las2shp.exe and README
shp2las.exe and README
laszip.exe and README and paper and video
las2txt.exe and README
txt2las.exe and README
lascolor.exe and README
lasoptimize.exe and README
lascontrol.exe and README


## PDAL - Point Data Abstraction Library



[PDAL](https://pdal.io/) is a C++ BSD library for translating and manipulating point cloud data. It is very much like the GDAL library which handles raster and vector data.

# GEDI

Global Ecosystem Dynamics Investigation is a NASA mission to measure how deforestation has contributed to atmospheric CO₂ concentrations. A full-waveform LIDAR was attached to the International Space Station to provide the first global, high-resolution observations of forest vertical structure.

[The Global Ecosystem Dynamics Investigation: High-resolution laser ranging of the Earth’s forests and topography](https://www.sciencedirect.com/science/article/pii/S2666017220300018)

Python tutorials:
https://git.earthdata.nasa.gov/projects/LPDUR/repos/gedi-tutorials/browse

R Package rGEDI:
https://github.com/carlos-alberto-silva/rGEDI

### Download trick

To drastically reduce the amount of data that necessary to download (through server side spatial filtering), follow the following steps.

1. Using the [GEDI Finder](https://lpdaacsvc.cr.usgs.gov/services/gedifinder) API, generate a list of the files for download

2. Go to "https://search.earthdata.nasa.gov/search" and type "GEDI" in the search bar

3. Pick the "GEDI L2A Elevation and Height Metrics Data Global Footprint Level V001" option

4. copy the comma separated list of files we want to download (which we created from steps 0A-0B
using the gedifinder API to calculate the files that correspond to our pixels. If we chose not to 
perform this optional step, we can instead just query the gedifinder API using the UK's geographical bounding box 
coordinates to get a list of files that's only slightly bigger (around 15-20%) than using the optional step, 
with the benefit being that we don't waste a lot of time)

5. Click "download files" and select customize. Then insert UK's bounding box coordinates (so that 
we can select only the points we need from each individual file)

6. Wait for orders to complete and check email to get link to data. 

7. click on the html and download zip files one by one

8. Place all zip files in suitably named directories and run code from Jupyter notebook

9. follow the instructions in the code comments and run code (The code may have to be rerun 
a few times as per the instructions, with slight modifications each time; once per order.
 We can maybe workout a loop to do this but this has been hard)
