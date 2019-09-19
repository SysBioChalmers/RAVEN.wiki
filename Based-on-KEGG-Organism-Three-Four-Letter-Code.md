## Based on KEGG Organism Three-Four Letter Code

If the target organism is listed in [KEGG Species List](https://www.genome.jp/kegg/catalog/org_list4.html), one can quickly reconstruct the model based on existing KEGG Orthology associations for such species. Protein multi-FASTA file is not needed in such reconstruction. For instance, the model for _Saccharomyces cerevisiae_ can be obtained by running the following command:
```matlab
model=getKEGGModelForOrganism('sce');
```