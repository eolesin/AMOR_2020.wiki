### Step 1: Create variables for sample files (Just following Anvio docs here)
```
R1s=`ls 01_QC/*QUALITY_PASSED_R1* | python -c 'import sys; print(",".join([x.strip() for x in sys.stdin.readlines()]))'`
R2s=`ls 01_QC/*QUALITY_PASSED_R2* | python -c 'import sys; print(",".join([x.strip() for x in sys.stdin.readlines()]))'`

```
### Step 2: Co-assemble with MegaHit.

```
megahit -1 $R1s -2 $R2s --min-contig-len $MIN_CONTIG_SIZE -m 0.85 -o 02_ASSEMBLY/ -t $NUM_THREADS 
# replace $MIN_CONTIG_SIZE and $NUM_THREADS with values you actually want.
```