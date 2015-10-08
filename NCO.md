# Useful NCO Commands #

*NB_IN PROGRESS*

We use netcdf files in oceanography a 
lot. C is not the most familiar language 
to most of us, but it's fast and efficient.
The NCO are built using C so are super fast 
but have a really easy to use interface.

## Averaging ##

    ncra File.nc Averagedfile.nc
    ncra -O File.nc File.nc
    ncra -d T,1,12 File.nc Averagedfile.nc

* [-O] Overwrite with averaged file
* [-d what dimensions along]
* [-v which variables]
* [1,12 from 1 to 12 timesteps i.e. monthly 
   to yearly]

## Concatenating ##

    ncrcat File1.nc File2.nc File1_then2.nc

## Splitting ##

    ncks 

[kitchen sink - want to split a file up]

## Compressing ##

    nccopy -d9 file.nc compressed_file.nc

(netcdf4 compression)