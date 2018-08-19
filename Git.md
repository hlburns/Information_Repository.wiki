# Git and github #

## Installation ##

Download the source code from github Git.2.10 etc
[Here](https://www.kernel.org/pub/software/scm/git/git-2.1.2.tar.gz)
Extract it and move it over to your home directory
Simply :
````bash                     
    cd Git.2.10  
    make && make install 
````

This creates your git commands right here!
My set up is move this to

    ~/bin/gitfolder

and simply add:
````bash  
    export PATH=/home/user/bin/git/:$PATH 
````
to .bashrc
````bash  
    source ./.bashrc  to update and check 
    git --version 
````
## Csh install: ##
Same as bash (if make && make install don't work try ./make )
My set up is move this to

    ~/bin/gitfolder

and simply add:
````csh
    setenv PATH "/home/user/bin/git/:$PATH"
````
to **.cshrc**
````csh
    source ./.cshrc  to update and check
    git --version
````
## Setting up git: ##

sign up online
(use your username and password chosen)
````bash
    git config --global user.name "your-name"
    git config --global user.email "your-email"
````
cd to directory and type
````bash
    git init
    git status
````
-If you use emacs I would remove the buffers here!
````bash
    git add . #Adds all files to the repo
    git commit -a -m "first commit"
````
**First create a new repo online and get the URL**
````bash
    git remote add origin https://github.com/username/repo.git
    git push -u origin master # Adds to master branch
````
## Troubleshooting ##

If you get an error here please try 
````bash
    git config http.sslVerify "false"
````
 and repeat - Some computers are slightly different and you just can't 
 get the OpenSSL to verify stuff
 Still having trouble - you may need to update open SSL please see the file
 OpenSSL

git diff error (to see what has changed)
 You may encounter a crazy message. To fix this:
````bash
    git config --global core.pager 'less -R'
````