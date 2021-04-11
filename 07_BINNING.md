```
for SET in `cat set.txt`; 
    do anvi-cluster-contigs -p 07_MERGED_PROFILES/$SET-MERGED-PROFILE/PROFILE.db \
        -c 04_CONTIGS/$SET-CONTIGS.db -C CONCOCT --driver concoct \
        --just-do-it --num-threads 40; 
done
```
I performed this using CONCOCT, METABAT2, and MAXBIN2. 