# .login #

This sets up your linux environment before reading in .cshrc or .bashrc. 

This file can automatically load software through the `` setup `` and the `` module`` commands. There are currently two in use as there is a move to the new CentOS operating system that is in progress, this OS will use ``module``

Below is an example file from Jeff:

````csh
##  Setup my Linux environment
##  ==========================
if ( $?NERCARCH ) then
# Don't set up the full environment on the gateway systems
  if ( $NERCARCH == "linux" && $HOST_NAME != "charon" && $HOST_NAME != "cerberus" ) then
#   Decide what sort of linux box it is
#   This test possibly needs some revision
    set Linux_x86_64 = `uname -a | grep -e "x86_64 x86_64 x86_64" | wc -l`
    if ( $Linux_x86_64 > 0 ) then
#     Decide which sort of linux x86_64 box it is
      if ( -f /etc/centos-release || -f /etc/redhat-release ) then
#       Systems with CentOS or RedHat OS (any version number)
#       -----------------------------------------------------
#       These should be functionally identical
        module load intel_compiler/14.0.4
        module load hdf5/1.8.15
        module load netcdf/4.3.3.1
        module load ncview/2.1.5
        module load nco/4.5.0
        module load anaconda/2.2.0
       else if ( $HOST_NAME == "mnemosyne" || $HOST_NAME == "tethys" \
          || $HOST_NAME == "themis" || $HOST_NAME == "iapetus" \
          || $HOST_NAME == "corryvreckan" || $HOST_NAME == "theia" ) then
#       Linux x86_64 SLES compute servers in machine room
#       -------------------------------------------------
        setup v12.1 intel_compilers
        setup v6.9 ferret
        setup v2014.10.29 anaconda
        setup v2.1.2 ncview
       else
#       Default for standard linux SLED desktop workstations
#       ----------------------------------------------------
#       do standard nerc package-style setups
        setup v12.1 intel_compilers
        setup v6.9 ferret
        setup v2014.10.29 anaconda
#        setup v2.1.2 ncview
#       Warning! This version of ncview can interact
#       badly with other netCDF-ralated programs
      endif
    endif
  endif
endif

setenv ERESIZE 'no'
setenv NEINIT 'key ] = csle'

exit

````