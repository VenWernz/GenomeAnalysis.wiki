### Timmomatic
In my first Trimmomatic run I had these settings:
```
ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/rackham/adapters/TrueSeq3-PE.fa:2:30:10:2:keepBothReads LEADING:36 TRAILING:36 SLIDINGWINDOW:4:15 MINLEN:36 
```
But then when I looked more closely at my sequences before the trim I can see that these settings is definitely not the best for the sequences I have. What I can see is that the forward sequence already look good and do not need trimming and that it is the reverse sequence that needs the trimming. This trimming is only needed at the end of the sequence, the rest looks good. When I look at the Adapter content I can see that this is at zero and therefore I do not need the ILLUMINACLIP.
<img width="500" alt="Screenshot 2022-04-08 at 13 56 59" src="https://user-images.githubusercontent.com/98101586/162430982-229fc829-8350-4837-9f15-2d25b3b14f16.png">

