# How to use PBS on Charlie

## CFE vs C1

Charlie is Bigelow’s High Performance Computer, cfe is the front end of Charlie, and c1 is one of machines that is part of Charlie. The front end is the space that someone looking to use Charlie would log in on to request time and resources for their particular job. Then PBS, a job scheduling software, will direct the job to the appropriate machine to be run. In this way we can submit jobs from cfe to be run on c1 and we never log on to c1 directly. 

Not logging on to c1 to submit jobs directly is a good thing, because we can much more efficiently schedule computing resources using PBS and submitting jobs from cfe. In short, we will only use cfe as a log in and file management platform, all jobs must be sent to c1 through the scheduler to be run.   

## Submitting a job from CFE

In order to submit a job to the PBS scheduler from cfe, first we will write a submission script. To write your first submission script, create a new file called _submission.sh_ and follow the steps outlined in the **Submission Script Guidelines** section. 

Once you have completed your submission.sh script, and saved it in your home directory on cfe, then simply type the command
`qsub submission.sh` on the command line.

If everything has worked correctly PBS will print the jobID tag to your terminal screen. It is important to remember the jobID since without it you will not be able to access the job if you need to modify parameters, or delete it.


For example, when we type `qsub submission.sh` on the command line, PBS prints `787.cfe1`, so our jobID is 787.cfe1.

## Interactive Jobs (for development and debugging)

Interactive jobs allow the user to log on to c1 via a scheduled session for the purpose of debugging or new feature development. An interactive job can be created by typing `qsub -I submission.sh` on the command line. This submission.sh script will be different than the ones used above in that it will only contain PBS directives leaving out any code that refers to jobs that you would like to test. A PBS directive starts with a # symbol followed by commands that tell PBS how much memory and time to allow you to use on Charlie. An example submission script for an interactive session is shown below:

```
#!/bin/sh
#PBS -l walltime=1:00:00 
#PBS -l select=1:ncpus=1
#PBS -q debug
```

The above script requests a session on c1 lasting 1 hour and using 1 cpu. For most jobs a single cpu will be sufficient, unless working with parallel programs. In this way, after 1 hour, our session will close automatically. The final line in our submission script `#PBS -q debug` tells PBS which queue we would like to use. When using an interactive session there are two possible queues that a user might want to use. The debug queue is good for testing new code and has a maximum job wall time of 1 hour. The develop queue, which someone might use if they are testing something larger like a new feature has a maximum job wall time of 8 hours, and can be accessed by changing the command in the last line to `#PBS -q devel`.


## Modify job Parameters
TODO: Particularly for interactive sessions

## View Job Status

We can monitor how our submitted jobs are progressing by typing `qstat` on the command line. This will generate a table similar to the one below. Here the user vcc is running the submission script script_name three times. In the status (S) column, two jobs are marked with E
```
Job id            Name             User              Time Use S Queue
----------------  ---------------- ----------------  -------- - -----
790.cfe1          script_name      vcc               00:00:00 E normal          
791.cfe1          script_name      vcc               00:00:00 E normal          
792.cfe1          script_name      vcc               00:00:00 R normal 
```

TODO: how to use qstat (qstat -a). Using `watch qstat` for realtime status

## Delete a Job

Deleting a jobs using PBS is easy. Simply type the command `qdel <job ID>` into the command line while logged in on cfe. For instance, if we were to delete the submission.sh job submission from above, the command would be `qdel 787.cfe1`.

## Submission Script Guidelines:
 - Create example BASH scripts for submitting jobs, submitting multiple jobs using loops, etc. These should be well commented (i.e. a comment for almost every line of code) so that they are self explanatory.