1. `module use /mod/bigelow`
1. `module load R/dada2`
1. `R`

When using the learnErrors function, set multithread equal to the number of cpus available (e.g. 100): `errF <- learnErrors(filtFs, multithread=100)`
