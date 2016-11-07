# Useful command line tools #

**Find a nifty trick => put it here :)**

## Spelling ##
````bash
    aspell -c file.txt # [Interactive spellcheck]
    aspell -t -c file.tex # [-t tell it to ignore latex macros]
````    
## grep editing ##
````bash
    grep -v "phrases to be removed" File1 > Fileminusline
````
*I autogenerate .bib files and this is great for removing 
 URLs and other crap*

# sed #
````bash
    sed -i 's/orignal_string/replacement_string/g' file
````
*sed has a range of useful tricks, double spacing, 
 comma separating, line nos etc. this is just find 
 and replace*
**NB** On some OS such as Mac you need to use:
````bash
    sed -i.bak 's/orignal_string/replacement_string/g' file
````
Here is an example script of how I autogenerate Job submission scripts (autogenfile.sh):

````bash
#!/bin/bash                                                                                           

for i in {0..300}
    do
       val=$i
       val2=$(($i + 1))
       sed -e s/next$val/next$val2/g <J$val >J$val2

    done


````

This takes file J0 finds the line next0 and replaces it with next2 in the new file called J2 and so on...
You need to ````` chmod 755 autogenfile.sh```` and then just run it to autogenerate files from your starting file.
 
# bash #
````bash
    while [ -d /proc/PROCID ]; do sleep 1; done && command &
````
 If you want to go to lunch but in 5 mins you need to run
 the next command after another just finds the tasks ID 
 using ps and tell it to sleep until its done:
````bash
    ps fe -u $USER # [list all my processes]
````

# [awk](http://www.grymoire.com/Unix/Awk.html) #

Compare two columns of different files and print if it matches

````bash
awk 'NR==FNR{c[$1]++;next};c[$1] == 0' file1 file2 
````

this gives some specific info for the computer to read in the file and save in a "c array" the ````c[$1]```` tell its to look at column 1

# File sizes #

````bash

du -sh * # Size of folders in a directory

du -sh {.??,}* # include hidden folders!

````

in home directory (see hidden folders!)

# Latex diff #

latexdiff --append-context2cmd="abstract" file_original.tex file_edited.tex > changes.tex &
