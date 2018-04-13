### 1. Start an interactive session on c1 or c2:

For c1:
```
qsub -I -q route -l walltime=8:00:00 -l ncpus=5,mem=32G -N jupyter-interactive
```

for c2:
```
qsub -I -V -q scgc-route -l walltime=8:00:00 -l ncpus=2,mem=32G  -N jupyter-interactive
```

### 2. Navigate to your notebooks directory, set up environment:

Run:
```
module load anaconda3

unset XDG_RUNTIME_DIR

```  


### 3. Start a jupyter notebook session

Run:


On c2:
```
jupyter notebook --no-browser --port=8888
```

On c1, the local ip address is required:
```
jupyter notebook --no-browser --port=8888 --ip=127.0.0.1
```

### 4. Then in a terminal on your local machine, enter:

```
ssh -t -t julia@cfe.bigelow.org -L 8888:localhost:8888 ssh c2 -L 8888:localhost:8888
```

... changing c2 to c1 if your session is on c1...

### 5. Copy and paste the URL from your notebook session into a browser on your local machine.