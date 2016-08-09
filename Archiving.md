When running ocean models you can end up with TBs of data, that you might not quite be ready to delete. So here's my archiving procedure for output binary/ netcdf files.

1. Time average netcdf files
<br/><br/><pre><code>private bool ItemTwo()
    {
   
````bash
        #!/bin/bash
        for file in folder_pattern/fpat
         do 
          ncra -O "${file}" "${file}"
         done
````
}</code></pre>

2. Remove excess standard output. I only want one tile of info:
````bash
#!/bin/bash
for file in folder_pattern/fname
do 
  mv -i "${file}" "${file/fname/output}"
done
rm -f folder_pattern/fpat
````

This takes you file STDOUT0001 (fname) and changes its name to output and then removes the rest using wild cards to establish you folder and file pattern.

3. Now you have directories with timeaveraged outputs and only one STDOUT per run. Lets tar and compress them:
````bash
#!/bin/bash
tar cvfj spinup.bz2 folder_pattern
````
You can either set a folder pattern or make a spinup dir with any readme or input files.

**NOTE** bz2 is max compression so slower than tar.gz

4. Extract you data if you need it:
````bash
tar -xvf spinup.tar.bz2
````
