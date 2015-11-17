# Useful PBS commands #

simple submission:

````bash

qsub pbs.script # submit job

qstat # show queued jobs

qstat -a # more info

qdel job_id # cancel job

showstart job_id # estimated start time

````

Chain jobs

````bash


qsub -W depend=afterok:<JOBID> pbs.script

````
