Compile list of remote sensing resources here

## GEDI resources

Python tutorials:
https://git.earthdata.nasa.gov/projects/LPDUR/repos/gedi-tutorials/browse

R Package rGEDI:
https://github.com/carlos-alberto-silva/rGEDI

### Download trick

To drastically reduce the amount of data that necessary to download (through server side spatial filtering), follow the following steps.

1. Using the [GEDI Finder](https://lpdaacsvc.cr.usgs.gov/services/gedifinder) API, generate a list of the files 

1- Go to "https://search.earthdata.nasa.gov/search" and type "GEDI" in the search bar

2- Pick the "GEDI L2A Elevation and Height Metrics Data Global Footprint Level V001" option

3- copy the comma separated list of files we want to download (which we created from steps 0A-0B
using the gedifinder API to calculate the files that correspond to our pixels. If we chose not to 
perform this optional step, we can instead just query the gedifinder API using the UK's geographical bounding box 
coordinates to get a list of files that's only slightly bigger (around 15-20%) than using the optional step, 
with the benefit being that we don't waste a lot of time)

4- Click "download files" and select customize. Then insert UK's bounding box coordinates (so that 
we can select only the points we need from each individual file)

5- Wait for orders to complete and check email to get link to data. 

6- click on the html and download zip files one by one

7- Place all zip files in suitably named directories and run code from Jupyter notebook

8- follow the instructions in the code comments and run code (The code may have to be rerun 
a few times as per the instructions, with slight modifications each time; once per order.
 We can maybe workout a loop to do this but this has been hard)
