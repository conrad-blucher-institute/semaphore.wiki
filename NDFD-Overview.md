
[NDFD](https://vlab.noaa.gov/web/mdl/ndfd) stands for _National Digital Forecast Database_ and is a database of forecast data maintained by the National Weather Service. The database contains a suite of gridded forecasts for standard meteorological and oceanic weather elements such as wind speed and direction, air temperature, and wave height.

The database is updated twice per hour at 25 and 55 minutes after the hour _(*1)_.

The data from the generated forecasts are available through 5 different vehicles each one described in more detailed below.

1. as GRIB2 encoded file that are downloadable via HTTPS and FTPS
2. via an operational SOAP web service that provides coarse-resolution for original NDFD elements
3. via an experimental SOAP web service that provides fine-resolution for both original and new NDFD elements
4. via an operational REST web service that provides coarse-resolution for original NDFD elements
3. via an experimental REST web service that provides fine-resolution for both original and new NDFD elements

# GRIB2 Files

### Geographical sectors

NDFD GRIB2 files are organized by geographical sectors.  For the sectors relevant to South Texas see below (for up-to-date sector info see [NDFD geographical sectors](https://vlab.noaa.gov/web/mdl/ndfd-degrib-data-loc#what-are%C2%A0ndfd-sectors).  Each geographical sector has a dedicated folder (and thus URL) for the GRIB2 files.

* Southern plains includes all of Texa (AR.splains) - URL segment : 'DF.gr2/DC.ndfd/AR.splains/'
* Full CONUS (AR.conus) - URL segment: 'DF.gr2/DC.ndfd/AR.conus/'

### Weather elements classification and file names

Each NDFD GRIB2 file contains the predictions for a single weather element for a given geographical sector. For example, the wind speed predictions are contained in a file named 'ds.wspd.bin'. NDFD GRIB2 files are further organized in folder based on some categorization that is not yet clear to me and can differ by region_(*2)_. Most of the regions, including the Southern Plains, follow the below organization:

* VP.001-003: contains files for most common weather elements including air temperature, wind speed and direction, and wave height 
* VP.004-007: contains files for what appears to be more exotic weather elements although also contains duplicates from the 001-003 folder such as wind speed and directions (?!)
* VP.008-450: contains what looks like even more esoteric predictions

Files are named base on the weather element they provide predictions for and have a '.bin' extension.  For example wind speed predictions are in a file named 'ds.wspd.bin'.

Note that not all regions support all 3 folders.  The Southern Plains regions does support all three.  For a description and additional information of all weather elements, NDFD files and their contents and grids and sectors, see the attached spreadsheet.  To download the latest spreadsheet go to [NDFD Information Links](https://vlab.noaa.gov/web/mdl/ndfd-information-links) and scroll down to the NDFD Products and status section to see the link to download the spreadsheet.


### How to access the files

NDFD GRIB2 files are available through both https and ftp at the following base URL (for operational weather elements):
* https://tgftp.nws.noaa.gov/SL.us008001/ST.opnl/
* ftp://tgftp.nws.noaa.gov/SL.us008001/ST.opnl/

To obtain a file, we then construct the URL following this template:
[NDFDSpreadsheet.xls](https://github.com/user-attachments/files/16871658/NDFDSpreadsheet.xls)

`<base url><geagraphical sector><weather element classification><weather element file name>`

For example, to download the wind speed direction for the southern plains, use the following link

`ftp://tgftp.nws.noaa.gov/SL.us008001/ST.opnl/DF.gr2/DC.ndfd/AR.splains/VP.001-003/ds.wspd.bin'


# Operational SOAP and REST Services

# Experimental SOAP and REST Services


***

_(*1) As far as we are able to tell, NDFD generates forecasts with different offsets during the first half of the hour compared to during the second half of the hour (see also sample files in the testData folder):
 -- first half of the hour:
    - reference time is at the top of the hour (e.g, 1500)
    - time offset unit is hours, starts at 1 hour  and is in 1 hour increments.  so 1 hour, 2 hours, 3 hours, etc.
 -- second half of the hour:
    - reference time is at the bottom of the hour (e.g, 1530)
    - time offset unit is minutes, starts at 30 min (so the forecast is for the top of the hour) and is in 60 minutes increments.  so 30 min, 90 min, 150 min, etc._

_(*2) It appears that the weather elements are classified into groups numbered from 001 to 450 and the files are grouped in folder corresponding to that classification.  So, for example, all weather elements that fall into the groups 001 to 003 are in the folder 'VP.001-003'._