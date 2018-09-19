One way to calculate ANI is by using [pyani](https://github.com/widdowquinn/pyani).  pyani is installed within SCGC's anaconda3 module, and can be run on c1 and c2.

To run pyani: 

1. place all fasta files that you'd like to compare into a directory  
2. Load SCGC's anaconda3 module

```
module use /mnt/scgc_nfs/opt/modulefiles/common

module load anaconda3
```

3. Run pyani:  
```
average_nucleotide_identity.py -o {outfile} -i {contig_directory} -m {choose_method, we use ANIb} --workers {threads}
```

Example PBS script:

```
#!/bin/bash                                                                                                             

## set name of PBS job                                                                                                  
#PBS -N pyani                                                                             

## set the queue                                                                                                        
#PBS -q scgc-route
#PBS -l walltime=96:00:00                                                                                               
#PBS -l mem=10G

#PBS -l ncpus=30                                                                       
                                                 
#PBS -j oe                                                                                              
#PBS -o /home/julia/out/180724_pyani.out


module unload anaconda
module load anaconda3

indir=/mnt/scgc/simon/simonsproject/contigs/
outdir = /mnt/scgc/simon/simonsproject/ani_out/

mkdir $outdir

average_nucleotide_identity.py -o ${outdir} \
-i ${indir} -m ANIb --workers 30
```
