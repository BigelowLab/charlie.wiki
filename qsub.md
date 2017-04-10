[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22558.svg)](https://doi.org/10.5281/zenodo.22558)

## PBS job submission directives

Directives are job specific requirements given to the job scheduler.

The most important directives are those that request resources.  The most common are the wallclock time limit (the maximum time the job is allowed to run) and the number of processors required to run the job.  For example, to run an MPI job with 16 processes for up to 100 hours on a cluster with 8 cores per compute node, the PBS directives are

`#PBS -l walltime=100:00:00`  
`#PBS -l select=2:mpiprocs=8`  

A job submitted with these requests runs for 100 hours at most; after this limit expires, the job is terminated regardless of whether the processing finished or not.  Normally, the wallclock time should be conservative, allowing the job to finish normally (and terminate) before the limit is reached.

Also, the job is allocated two compute nodes (select=2) and each node is scheduled to run 8 MPI processes (mpiprocs=8).  It is the task of the user to instruct mpirun to use this allocation appropriately, i.e. to start 16 processes which are mapped to the 16 cores available for the job.  More information on how tu run MPI application can be found in this guide.

## Command Line
You can submit jobs without a submit script, but it can be more cumbersome.

Submit a simple job to the general routing queue (route)

`qsub -q route -- /bin/sleep 10`  

***

Submit a job with the following parameters:
* Name: script-name
* Queue: route
* Walltime (runtime): 5 minutes
* cpus: 1
* error directory: /home/user/err
* output directory: /home/user/out

`qsub -N script-name -V -q route -l walltime=00:00:05 -l select=1:ncpus=1 -e /home/user/err/ -o /home/user/out/ -- /bin/sleep 10`  

```bash
```