```


#our group for the hifi was 80x

#fasta output hifi 1700 0.4 hap2
awk '/^S/{print ">"$2;print $3}' Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap2.p_ctg.gfa > Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap2.p_ctg.fasta
#stats hifi 1700
/sphinx_local/software/bbmap/stats.sh -Xmx10g in=Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap2.p_ctg.fasta > Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap2.p_ctg.stats.txt


```