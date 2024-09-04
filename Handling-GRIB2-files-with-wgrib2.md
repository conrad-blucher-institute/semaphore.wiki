To handle grib2 files and extract data from them, you need one of the utility tools that can load the files and query them.  The two main ones out there are wgrib2 and degrib.  This page provides information about wgrib2.

wgrib2 is a console app.  You use it to execute queries against a grib2 encoded file.  To use wgrib2, you have to download the source code and compile it. This can be done both on Linux and Windows. However, if you are using Windows, we recommend using WSL on windows and compiling wgrib2 under that WSL instance.  Once you have wgrib2 compiled locally, you can use it from a terminal or invoke it from a script or program such as a python script.

# Getting data out of a grib2 file

wgrib2 works by giving it the path to a gib2 file (does not have to have the grib2 extension) and then passing it some parameters that specify the data you are looking for in the file. For example, the command:

` wgrib2 myfile.grib2 -match ':TMP:|:TKE:' -lon -97.7000 30.283 `


# Getting and compiling wgrib2

_most of the steps in this section are from the WxGuy [this post](https://wxguy.in/posts/install-wgrib2-on-linux/) and [this post](https://gist.github.com/wxguy/945d18af773c2208a33a5e0429a4b813) and a little of [this post](https://www.cpc.ncep.noaa.gov/products/wesley/wgrib2/compile_questions.html) but the below are the steps I ran when installing and running wgrib2 on my linux-based laptop._


### 1. install all necessary dependencies

`sudo apt-get install -y build-essential libaec-dev zlib1g-dev libcurl4-openssl-dev libboost-dev curl wget zip unzip bzip2 gfortran gcc g++`

### 2. download the source code to a temporary folder and extract it

` wget https://www.ftp.cpc.ncep.noaa.gov/wd51we/wgrib2/wgrib2.tgz `

` tar -xzvf wgrib2.tgz `

### 3.  This will unzip the tar file into a subfolder called grib2. Make that the current folder. Before you can compile the code you need to set the C++ and the fortran compilers by running:

` export CC=gcc ` and

` export FC=gfortran `

### 4. compile the code by running the make command

` make `

### 5. if you get an error at that point about cmake not being installed, install it by running

` sudo apt install cmake `

### 6. ...^...^... compiling that code takes a while ....

### 7.  The compilation will create a wgrib2 subfolder (yeah that's a lot of nested subfolders). Test that everything compiled ok by checking the configuration:

` wgrib2/wgrib2 -config ` if you are still in the grib2 subfolder or

` ./wgrib2 -config ` if you are in the wgrib2 subfolder

### 8. at this point i recommend copying the wgrib2 executable into somewhere along your path, such as your user bin folder, so that you can invoke wgrib2 from anywhere including folders that contain grib2 files

` sudo cp -rfv wgrib2/wgrib2 /usr/local/bin/wgrib2 `

### 9. Might not be a bad idea to go clean up the folder that contains the tar file and the source files
