# Useful Extras #

1. Virtual environments         
2. No screen sessions                             
3. Debugging                                      

Read the conda [cheatsheet](http://know.continuum.io/rs/387-XNW-688/images/conda-cheatsheet.pdf?mkt_tok=eyJpIjoiT0dOak9UTXdaakl3TVdNNCIsInQiOiJ3dWpOTkxxemZuanJ5WUlneVVxSVpxUysrakI1cXFkYlNoYUZScDJhZEY1NDZkZFJ0NEozTWpPYzFFYWhsRjAyc1VJeGtTUm1XU1gwVzdcLzRRNmtUZXVaOGg3bEhuSzZrd000WVllSWNBTkk9In0%3D)!

## 1) Virtual Environments Does not work with current version of conda! ##

### Alternative ###
**in bash**

````bash

module load anaconda
conda create -n CentOS python
source activate CentOS 
````

You must keep module load anaconda in your .login or .bash_profile

**Old systems **

````bash

setup load anaconda
bash
conda create -n SLED python
source activate SLED 
````
You must keep setup anaconda in your .login

You must maintain 2 environments to use both operating systems. If you use ipython you will need to look at kernel spec:
[Follow these steps!!](http://help.pythonanywhere.com/pages/IPythonNotebookVirtualenvs)

If you want to update and extra packages you can install them by setting up a virtual environment:
````csh
    setup v2014.10.29 anaconda
    conda create -n my_anaconda --clone=/nerc/packages/anaconda/v2014.10.29/anaconda
````
*Bash:*
````bash
    source activate my_anaconda # In bash shell, add to .bashrc and you're done!
````
*CSH (nocs default):*
````csh
     source ~/.conda/envs/bin/activate my_anaconda 
````
then add to .cshrc
````csh     
      source ~/.conda/envs/bin/activate my_anaconda
      setenv PATH "/noc/users/${USER}/.conda/envs/my_root/bin:${PATH}"
````
**You will need to restart any notebooks for this to take effect!**

You can now:
````bash
     conda install <package>
     pip install <package>
     conda update <package>
````

For full integration with NOCs systems, you need 3 environments: 1 for the old systems Themis, Tethys, Theia etc and 2 for CentOS Thalassa/ thalassa2 and typhoon *NB note ipython version 4 has different syntax (Thalassa new version!!!)*

I added the following lines to my .bashrc to accommodate the short-term requirement for multiple environments. There are a few library discrepancies between CentOS and SUSE when using Anaconda  

````bash

        if [ "$(lsb_release -ic | grep CentOS | wc -l)" -gt "0" ]; then
            if [ "$(hostname)" = "typhoon" ]; then
                source .conda/envs/my_anaconda3/bin/activate my_anaconda3
            else
                source .conda/envs/my_anaconda2/bin/activate my_anaconda2
            fi
        else
            source .conda/envs/my_anaconda/bin/activate my_anaconda

````
Keep track of the size by 

````bash

du -sh {.??,}*

````

in home directory (see hidden folders!)

### Multiple Virtual Environments ## 

[Follow these steps!!](http://help.pythonanywhere.com/pages/IPythonNotebookVirtualenvs)

***

## 2) No screen ##

You can run a notebook server fully in the background:
````bash
    ipython notebook --profile=<profilename> > ~/output.txt &
````
now this will be hard to kill so you need to know this command:
````bash
    ps fe -u $USER 
````
This will list all your processes to kill one of them:
````bash
    kill -9 <process ID>
````
***

## 3) Debugging ##


Anytime I find a problem I'll add the problem and fix here 
to help others save time:

* Backends: Trouble with PySide/ matplotlib - you will need to edit:

   /noc/users/hb1g13/.config/matplotlib/matplotlibrc
 
  *Normally I find switching away from Pyside fixes most things!*

If you are using a more complex setup that might not be the right config file
you can find out using:
````python
    import matplotlib
    matplotlib.matplotlib_fname()
````
* Kernal randomly dying with following error:
    
    ipython notebook kernal died : cannot connect to X server localhost:20.0

**FIX:** ````%matplotlib inline````

 This is some crazy X forwarding error - I don't know why it's not being 
 picked up in profile config file :s


## Ipython 4.0 ##

Ipython and juypter have split to decrease functionality. The major effect is the removal of profiles!

you now must write in the full path to the files you wish to include 

````bash

ipython notebook --profile=profile name

# becomes:

jupyter notebook --config=~/.ipython/profile_profilename/ipython_notebook_config.py 

````

 
