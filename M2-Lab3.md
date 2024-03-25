###Genome Assessment
```
#make a directory for busco stuff
mkdir busco
cd busco

#need to move the fasta instead of linking to it.
cp Sassafras_V1.0_with_Hi-C_1700_0.45_group.hic.hap2.p_ctg.noseq.fasta .



singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco --help

spack load py-pandas/wbl4hvd
spack load py-biopython/2kcwn4f

#chloroplast allignments
minimap2 -t 5 -x asm5 Sassafras_albidum_chloroplast.fa Sassafras_V1.0_with_Hi-C_1700_0.45_group.hic_hap2.p_ctg.fa > ChloAlignment.paf

#find the list of mapping scaffolds
python3 find_scaffolds_by_paf_coverage.py ChloAlignment.paf > ChloAlignment_list.txt

#remove the mapping scaffolds
python remove_contigs_by_name.py ChloAlignment_list.txt Sassafras_V1.0_with_Hi-C_1700_0.45_group.hic_hap2.p_ctg.fa > assembly-CHLO_filtered.fa

#mitochondria allignments
minimap2 -t 5 -x asm5 Cinnamomum_camphora_mitochondrion.fa Sassafras_V1.0_with_Hi-C_1700_0.45_group.hic_hap2.p_ctg.fa > MiAlignment.paf

python3 find_scaffolds_by_paf_coverage.py MiAlignment.paf > MiAlignment_list.txt

```