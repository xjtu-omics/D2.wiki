# Introduction
D3 is a fast and accurate tool for computing **D**NA **D**ensity and **D**istance to periphrery (DisTP). Previous works of genome structures mainly focused on interactions, due to the prevalence of contact-capture based technologies. However, in our paper, we proved that DNA density and DisTP are tightly correlated with various genetic markers from multiple omics. Furthermore, we conclude a universal transcriptional pattern on density-DisTP matrix among the species, to reveal the relationship between chromatin transciptional states with density and DisTP. Besides, there are also some other findings. For example, CTCF and Cohesin located at inside, suggesting they do not anticipate the genome construction near the periphery. L1 (LINE1), in contrust, mainly located at periphery, providing a new construction mechanism. To see the complete analysis, please check our paper.

#  Tipycal Workflow
## Compute DNA Density and DisTP
**D3.py D3** and **D3.py D3s** compute the **DNA density and DisTP**.
  ```
  python D3.py D3 [options] <3dg_file> <index_file> <output>
  python D3.py D3s [options] <3dg_dir> <index_file> <out_dir>
  ```
## Construct Density-DisTP Matrix
**D3.py sta** gives the density and DisTP **ranges**, and a scatter plot as below.    
**D3.py map** puts the bins on **density-DisTP matrix**, and stores the probability of genomic bins appearing at matrix bins (states).    
**D3.py ave** computes the **average and standard deviation (sd)** of density and DisTP.
  ```
  python D3.py sta test_result/den_dtp/den_dtp test_data/hg19_diplo_20k.window.bed test_result/test_map_sta
  python D3.py map test_result/den_dtp/den_dtp test_data/hg19_diplo_20k.window.bed test_result/test_map
  python D3.py ave test_map.txt test_ave.txt
  ```
## Marker Enrichment
**D3.py marks** indexes and concatenates the markers.    
**D3.py enrich** plotted the enrichments of markers individually.    
**D3.py hiera** ranks the matrix bins (states) by hierarchy cluster.    
```
python D3.py marks test_data/marks/ test_data/hg19_diplo_20k.window.bed test_mark.mark.txt
mkdir mark_enrich
python D3.py enrich test_map.txt test_mark.mark.txt mark_enrich/gm12878
python D3.py hiera test_map.txt test_mark.mark.txt test_hiera
```
