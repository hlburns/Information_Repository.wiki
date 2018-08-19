# Anaconda #

## Installation ##

Download [Here](http://continuum.io/downloads)

For linux machines:

```bash
chmod 755 Anaconda-2.0.1-Linux-x86.sh
bash Anaconda-2.0.1-Linux-x86.sh
```

(in csh you may need to type `./Anaconda-2.0.1-Linux-x86.sh`)

Once it's installed it'll add a line to your .bashrc 

If you are on a system using csh add the following to your .cshrc:

```csh
setenv PYTHONPATH "/pathtohomedir/$USER/anaconda/bin"
setenv PATH "/pathtohomedir/$USER/anaconda/bin:${PATH}"
```

You can check this all fine by typing:
```bash
which ipython
```

It should now point to your anaconda GREAT!

### NB ###

Anaconda is pretty big so you might want to clear some space:
```
conda clean -t # Will remove tarballs
conda clean -p # Will remove packages
```
## Installing packages ##
# Keeping up-to-date:
conda update conda
conda update anaconda
# You'll most likely need to install the netcdf4 package:
conda install netcdf4
# Personally I use the scipy.io netcdf module so leave out the large netcdf4
# module


#Finally if you want a nice GUI interface:
# Anaconda comes with 
spyder
# And you can set up the Ipython notebook (see spare txt file!)
# Which also tells you how to link kernels so you can type commands in 
# the QTconsol on your computer and run it on a NOCS machine.
# I just use the notebook but info for linking kernels is here.
# It takes a bit of fiddling so give yourself a day before you go away
# to figure it out if your using this to speed up working from home 
# with a dodgy internet connection.
http://ipython.org/ipython-doc/rel-1.1.0/interactive/qtconsole.html
