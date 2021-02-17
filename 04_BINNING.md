### Step 0. Prep the data for binning
Yet another loop. Round and round we go...
Within the 03_ASSEMBLIES directory:
```
for SET in `cat set.txt`
do
    anvi-script-reformat-fasta $SET/$SET-contigs.fa -l 2500 --simplify-names -o $SET.fa
    anvi-gen-contigs-database -f 04_CONTIGS/$SET.fa -o 04_CONTIGS/$SET-CONTIGS.db
done
```