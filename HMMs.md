## Pre-trained Hidden Markov Models (HMMs) for KEGG Orthology (KO) protein sets

For _de novo_ reconstruction of a GEM, the RAVEN function _getKEGGModelForOrganism_ can use HMMs trained on KO protein sets. Considering all RAVEN versions, two different pipelines were used to generate KO-specific HMMs:

* **For RAVEN 2.0 and later**: CD-HIT was used to obtain non-redundant representative KO protein sets thereby clustering proteins with the defined identity and overlap with the longest protein in the corresponding cluster threshold values. Multisequence alignment with MAFFT and training with HMMER 3.1b2 were then performed. The provided archives contain only pre-trained HMMs.

HMM sets can be downloaded **automatically** during GEM reconstruction from KEGG (set the *dataDir* parameter in *getKEGGModelForOrganism*). Alternatively, download links are provided below. The following HMM sets are available:

| dataDir | KEGG version | Phylogeny | Identity (%) | Overlap (%) |
|:-------:|:------------:|:---------:|:------------:|:-----------:|
|[euk100_kegg87](https://chalmersuniversity.box.com/shared/static/13x9tuuux0gkni0grw6fnhjdtziva4tp)|87.1|eukaryota|100|90
|[euk90_kegg87](https://chalmersuniversity.box.com/shared/static/gv8boei9nrt5s1od7da0nrtqx18a1k3f)|87.1|eukaryota|90|90
|[euk50_kegg87](https://chalmersuniversity.box.com/shared/static/f27ofcyu7s7xw1ftjrn864w3c0vgnksa)|87.1|eukaryota|50|90
|[prok100_kegg87](https://chalmersuniversity.box.com/shared/static/u8c7ljqnzzii7oxg6g36lp7cgtgwu4ci)|87.1|prokaryota|100|90
|[prok90_kegg87](https://chalmersuniversity.box.com/shared/static/u3z7s31q5be4zqpmmsxgvfb0ye1x2lez)|87.1|prokaryota|90|90
|[prok50_kegg87](https://chalmersuniversity.box.com/shared/static/rsug46hptvoy7hurooi6fsc1hz2f5b6v)|87.1|prokaryota|50|90

* **For RAVEN 1.9.0 and older**: HMMs were trained from KO protein sets based on KEGG Release 58.1. Multisequence alignment was performed with ClustalW2, whereas HMMs were trained with HMMER 2.3. All the associated proteins were used in multisequence alignment and HMMs training. In addition to pre-trained HMMs, the archives also contain multisequence alignment data. The following HMM sets are available:

| Dataset | KEGG version | Phylogeny |
|:-------:|:------------:|:---------:|
|[eukaryota](http://biomet-toolbox.chalmers.se/tools/downloadable/files/eukaryota.zip)|58.1|eukaryota
|[prokaryota](http://biomet-toolbox.chalmers.se/tools/downloadable/files/prokaryota.zip)|58.1|eukaryota