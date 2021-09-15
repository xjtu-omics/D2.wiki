# Introduction
D3 is a fast and accurate tool for computing **D**NA **D**ensity and **D**istance to periphrery (DisTP). Previous works of genome structures mainly focused on interactions, due to the prevalence of contact-capture based technologies. However, in our paper, we proved that DNA density and DisTP are tightly correlated with various genetic markers from multiple omics. Furthermore, we conclude a universal transcriptional pattern on density-DisTP matrix among the species, to reveal the relationship between chromatin transciptional states with density and DisTP. Besides, there are also some other findings. For example, CTCF and Cohesin located at inside, suggesting they do not anticipate the genome construction near the periphery. L1 (LINE1), in contrust, mainly located at periphery, providing a new construction mechanism. To see the complete analysis, please check our paper.

# Overflow of D3

#  Tipycal Workflow
Below is a typical workflow using the test data.
## Compute DNA Density and DisTP
D3.py D3 and D3.py D3s compute the DNA density and DisTP. The resulted DNA and DisTP are stored in bed-like format file.
  ```
  cd PATH/WHERE/D3/AT
  mkdir -p test_result/den_dtp
  
  python D3.py D3s test_data/dg_files test_data/hg19_diplo_20k.window.bed test_result/den_dtp
  ```
## Construct Density-DisTP Matrix
D3.py sta gives the density and DisTP ranges, and a scatter plot as below.

D3.py map puts the bins on density-DisTP matrix, and stores the probability of genomic bins appearing at matrix bins (states).

D3.py ave computes the average and standard deviation (sd) of density and DisTP.
  ```
  python D3.py sta test_result/den_dtp/den_dtp test_data/hg19_diplo_20k.window.bed test_result/test_map_sta
  python D3.py map test_result/den_dtp/den_dtp test_data/hg19_diplo_20k.window.bed test_result/test_map
  python D3.py ave test_map.txt test_ave.txt
  ```
 ![test_map_sta](https://user-images.githubusercontent.com/37327473/133371032-8a9061b8-c91f-4b9b-a143-a850fcafa32f.png)

## Marker Enrichment
D3.py marks indexes and concatenates the markers.
D3.py enrich plotted the enrichments of markers individually.
D3.py hiera ranks the matrix bins (states) by hierarchy cluster.
```
python D3.py marks test_data/marks/ test_data/hg19_diplo_20k.window.bed test_mark.mark.txt
mkdir mark_enrich
python D3.py enrich test_map.txt test_mark.mark.txt mark_enrich/gm12878
python D3.py hiera test_map.txt test_mark.mark.txt test_hiera
```
Markers Enrichments:
[gm12878_1-Active-Promoter_histplot.pdf](https://github.com/cyz0315/D3/files/7166776/gm12878_1-Active-Promoter_histplot.pdf)
[gm12878_13-Heterochrom_histplot.pdf](https://github.com/cyz0315/D3/files/7166777/gm12878_13-Heterochrom_histplot.pdf)

Hierarchy cluster:
[test_hiera_value_hierarchy.pdf](https://github.com/cyz0315/D3/files/7166779/test_hiera_value_hierarchy.pdf)
[test_hiera_hierarchy_hist.pdf](https://github.com/cyz0315/D3/files/7166780/test_hiera_hierarchy_hist.pdf)
