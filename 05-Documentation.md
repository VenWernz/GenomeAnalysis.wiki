# Linux documentation

Creating a soft link to my own directory so that I can access the data. Named the folder to the same name as the original file of my paper.
```
ln -s /proj/genomeanalysis2022/Genome_Analysis/1_Zhang_2017 1_Zhang_2017
```
Allocate a slurm job allocation (connecting to a working node).
```
salloc -A uppmax2022-2-5 -M snowy -p core -n 2 -t 00:00:00
--reservation=<code>
```
Commit and push to GitHub.
```
git add --all
git status 
git commit -m "<Add comment here>"
git push origin main
```
Start a sbatch job:
```
sbatch <name of script>
```
Transfer files from UPPMAX to our own computer:
```
scp username@rackham.UPPMAX.uu.se:/path/to/your/file .
```
Look if jobs are running in snowy:
```
jobinfo -M snowy -u vendz
```
Reserve a kernel on snowy:
```
salloc -A uppmax2022-2-5 -M snowy -p core -n 2 -t 04:00:00 --reservation=uppmax2022-2-5_4
```
Module load for running Rscript with DEseq2:
```
 module load R_packages/4.1.1
```
Interactive session for ACT:
```
interactive -A uppmax2022-2-5 -M snowy -p core -n 2 -t 04:00:00 --reservation=uppmax2022-2-5_10
```