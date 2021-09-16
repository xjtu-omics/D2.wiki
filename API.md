This page tells the basic usage of all D3 scripts. Notworthy, Output parameter in all APIs wanted a output prefix, while Out_file wanted a complete file name, including the file extension.
# Compute DNA Density and DisTP
## D3
**D3.py D3** compute the **DNA density and DisTP** of a **single** [3dg file](https://github.com/xjtu-omics/D3/wiki/File-Format#3dg-file). This scripts will output a [bed-like file (den_dtp file)](https://github.com/xjtu-omics/D3/wiki/File-Format#den_dtp) storing density and DisTP, and also a serials of scatter plots for manaully checking.
  ```
  python D3.py D3 [options] <3dg_file> <index_file> <output>
  Options:
    -d Bool         If is debug model. default: 0.
    -w Bool         If write to log. default: 0.
  ```
## D3s
**D3.py D3s** compute the **DNA density and DisTP** of **multiple** [3dg files](https://github.com/xjtu-omics/D3/wiki/File-Format#3dg-file), considering that one researcher always deals with multiple cells. To use it, please first put all related 3dg files in one directory and name each cell by its cell name. The script will find the files automatically. The output is simialr with **D3**, except a directory containing all the computed [den_dtp files](https://github.com/xjtu-omics/D3/wiki/File-Format#den_dtp) for further analysis.
  ```
  python D3.py D3 [options] <3dg_dir> <index_file> <output>
  Options:
    -d Bool         If is debug model. default: 0.
    -w Bool         If write to log. default: 0.
  ```
# Construct Density-DisTP Matrix
## sta
**D3.py sta** gives the density and DisTP **ranges**, and a scatter plot as below.    
D3 sta takes a directory of all related [den_dtp files](https://github.com/xjtu-omics/D3/wiki/File-Format#den_dtp) as input. It outputs the ranges to terminal, and also a scatter plot delineating the distributions.
```
python D3.py sta <den_dtp_dir> <index_file> <out_file>
```
## map
**D3.py map** puts the bins on **density-DisTP matrix**, and stores the probability of genomic bins appearing at matrix bins (states).    
D3 map takes the same input as **ave**. It outputs a [hist formatted file](https://github.com/xjtu-omics/D3/wiki/File-Format#hist) storing the probability of genomic bins appearing at states. This probability of a genomic bin showed how many cells appeared at the physical state. Noteworthy, the default ranges here are choosed based on 16 diploid cell types. It should work well among human and mouse diploid cells.
```
python D3.py map [options] <den_dtp_dir> <index_file> <out_file>
Options:
  -n Int         Bin number. default: 15
  -ei Float      Density min. default: 1
  -ea Float      Density max. default: 3.2
  -ti Float      DisTP min. default: 1.21
  -ta Float      DisTP max. default: 16
```
## ave
**D3.py ave** computes the **average and standard deviation (sd)** of density and DisTP. The average could represent all the cells from one cell type. The sd could show the stachosity. If -f is assigned, a scatter plot of average and sd will be outputted to figure out.
```
python D3.py ave [options] <hist_file> <out_file>
Options:
  -f STR         Figure output. default: None.
```
# Marker Enrichment
## marks
**D3.py marks** indexes and concatenates the markers. Markers should be in type of [bed file](https://github.com/xjtu-omics/D3/wiki/File-Format#marker-file). Please put all the interested markers in the **mark_dir** directory. Make sure **the markers genome is same as index_file**. The out_file will be a concatenated files of all the inputted markers.
```
python D3.py marks <mark_dir> <index_file> <out_file>
```
## enrich
**D3.py enrich** plotted the enrichments of markers **individually**. It will output every enrichment in figures into output.
```
python D3.py enrich [options] <hist_file> <mark_idx_file> <output>
Options:
  -t Str         Tissue name. default: empty 
  -v Float       Vmax and Vmin. default: 1.5
```
## hiera
**D3.py hiera** ranks the matrix bins (states) by **hierarchy cluster**. It will output three figures, the hierarchy result, the ranks at density-DisTP matrix and a cluster at density-DisTP matrix of four clusters. Nonetheless, the rank here sometimes is flipped. Use -f to flip it back.
```
python D3.py hiera [options] <hist_file> <mark_idx_file> <output>
Options:
  -v Float       Vmax and Vmin. default: 2 
  -f Flip        Either flip the ranking result. default: False
```