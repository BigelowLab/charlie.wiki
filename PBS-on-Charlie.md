# How to use PBS on Charlie

## CFE vs C1
TODO: What is the difference between cfe and c1 (i.e. which do you submit jobs from and which runs the jobs? Can you run jobs on cfe?)

Charlie is Bigelow’s High Performance Computer, cfe is the front end of Charlie, and c1 is one of machines that is part of Charlie. The front end is the space that someone looking to use Charlie would log-in on to request time and resources for their particular job. Then PBS, a job scheduling software, will direct the job to the appropriate machine to be run. In this way we can submit jobs from cfe to be run on c1 and we never log-on to c1 directly. Not logging on to c1 to submit jobs directly is a good thing, because we can more efficiently schedule computing resources using PBS, and thus we can maximize our computing power.     

## Submitting a job from CFE

There are two parts to submitting a job to c1.
TODO: Basic example of PBS job submitted using BASH script
include jobID explanation

## Interactive Jobs
TODO: How to test your code using an interactive job and the devel/debug queues

## Modify job parameters
TODO: Particularly for interactive sessions

## View job status
TODO: how to use qstat (including qstat -f, qstat -a). Using `watch qstat` for realtime status

## Delete a job

`qdel <job ID>`

## OTHER TODO's:
 - Create example BASH scripts for submitting jobs, submitting multiple jobs using loops, etc. These should be well commented (i.e. a comment for almost every line of code) so that they are self explanatory.