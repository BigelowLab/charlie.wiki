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

