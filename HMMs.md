## Pre-trained Hidden Markov Models (HMMs) for KEGG Orthology (KO) protein sets

For _de novo_ reconstruction of a GEM, the RAVEN function _getKEGGModelForOrganism_ can use HMMs trained on KO protein sets. Considering all RAVEN versions, two different pipelines were used to generate KO-specific HMMs:

* **Current pipeline**: starting with RAVEN v.1.9.1, CD-HIT was used to obtain non-redundant representative KO protein sets thereby clustering proteins with the defined identity and overlap with the longest protein in the corresponding cluster threshold values. Multisequence alignment with MAFFT and training with HMMER 3.1b2 were then performed. The provided archives contain only pre-trained HMMs.

HMM sets can be downloaded **automatically** during GEM reconstruction from KEGG (set the *dataDir* parameter in *getKEGGModelForOrganism*). Alternatively, download links are provided below. The following HMM sets are available:

| dataDir | KEGG version | Phylogeny | Identity (%) | Overlap (%) |
|:-------:|:------------:|:---------:|:------------:|:-----------:|
|[euk100_kegg82](http://biomet-toolbox.chalmers.se/tools/downloadable/files/euk100_kegg82.zip)|82.0|eukaryota|100|90
|[euk90_kegg82](http://biomet-toolbox.chalmers.se/tools/downloadable/files/euk100_kegg82.zip)|82.0|eukaryota|90|90
|[euk50_kegg82](http://biomet-toolbox.chalmers.se/tools/downloadable/files/euk100_kegg82.zip)|82.0|eukaryota|50|90
|[prok100_kegg82](http://biomet-toolbox.chalmers.se/tools/downloadable/files/euk100_kegg82.zip)|82.0|prokaryota|100|90
|[prok90_kegg82](http://biomet-toolbox.chalmers.se/tools/downloadable/files/euk100_kegg82.zip)|82.0|prokaryota|90|90
|[prok50_kegg82](http://biomet-toolbox.chalmers.se/tools/downloadable/files/euk100_kegg82.zip)|82.0|prokaryota|50|90

* **Old pipeline**: in older RAVEN versions (up to 1.9.0), HMMs were trained from KO protein sets, based on KEGG Release 58.1. Multisequence alignment was performed with ClustalW2, whereas HMMs were trained with HMMER 2.3. All the associated proteins were used in multisequence alignment and HMMs training. In addition to pre-trained HMMs, the archives also contain multisequence alignment data. The following HMM sets are available:

| Dataset | KEGG version | Phylogeny |
|:-------:|:------------:|:---------:|
|[eukaryota](http://biomet-toolbox.chalmers.se/tools/downloadable/files/euk100_kegg82.zip)|58.1|eukaryota
|[prokaryota](http://biomet-toolbox.chalmers.se/tools/downloadable/files/euk100_kegg82.zip)|58.1|eukaryota