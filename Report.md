### Timmomatic
In my first Trimmomatic I had these setting:
```
ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/rackham/adapters/TrueSeq3-PE.fa:2:30:10:2:keepBothReads LEADING:36 TRAILING:36 SLIDINGWINDOW:4:15 MINLEN:36 
```
But then when I looked more closely at my sequences before the trim I can see that these settings is definitely not the best for the sequences I have.