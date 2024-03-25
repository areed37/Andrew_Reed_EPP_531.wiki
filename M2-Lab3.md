###Genome Assessment
```
#make a directory for busco stuff
mkdir busco
cd busco

#need to move the fasta instead of linking to it.
cp Sassafras_V1.0_with_Hi-C_1700_0.45_group.hic.hap2.p_ctg.noseq.fasta .


singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco --help

```