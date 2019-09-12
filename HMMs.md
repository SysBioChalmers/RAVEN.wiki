## Pre-trained Hidden Markov Models (HMMs) for the KEGG Orthology specific protein sets

For the _de novo_ reconstruction of the genome-scale metabolic models from KEGG, the RAVEN function _getKEGGModelForOrganism_ can use KEGG Orthology specific HMMs for a homology search. This option does not require KEGG FTP Subscription and is recommended for the most users. Considering all RAVEN versions, the two different pipelines were used to generate the KEGG Orthology specific HMM sets:

* **The current pipeline**:
CD-HIT was used to obtain the non-redundant representative KEGG Orthology protein sets. This program does the protein clustering using the defined identity overlap threshold values with the longest protein in the corresponding cluster. Multi sequence alignment with MAFFT was then performed for such non-redundant protein sets. Finally, multi sequence alignments were used as input to HMMER to train the KEGG Orthology specific HMM sets. The HMM archives contain only pre-trained HMMs.
* **The classic pipeline**: No longer used since RAVEN 1.9.1. Only relevant for KEGG Release 58.1. No protein clustering before the multi sequence alignment was considered. The multi sequence alignment was performed with ClustalW2, whereas HMMs were trained with HMMER. The HMM archives contain pre-trained HMMs and multi sequence alignment data.
 
The HMM sets can be downloaded **automatically** during the model reconstruction from KEGG (set the *dataDir* parameter in *getKEGGModelForOrganism*). Alternatively, the download links are provided below. The following HMM sets are available:

| KEGG Release | Dataset/dataDir | Phylogeny | Software Used | CD-HIT Identity | CD-HIT Overlap |
|:------------:|:---------------:|:---------:|:-------------:|:---------------:|:--------------:|
|     91.0     | [euk100_kegg91](https://chalmersuniversity.box.com/shared/static/g54v35bgs7jkwnfkex67nv85izcgkrzd)<br>[euk90_kegg91](https://chalmersuniversity.box.com/shared/static/c9v85di90a2htiia8a7nhgwzmgtd0k4u)<br>[euk50_kegg91](https://chalmersuniversity.box.com/shared/static/w1713ndbplvdha26dj1n5oi826153lfp) | eukaryota | cd-hit-v4.8.1<br>mafft-7.427<br>hmmer-3.2.1 | 100%<br>90%<br>50% | 90% |
|     91.0     | [prok100_kegg91](https://chalmersuniversity.box.com/shared/static/3h8a21cjc0mifj9mqrwlpdoxq8g6u02d)<br>[prok90_kegg91](https://chalmersuniversity.box.com/shared/static/vvwvdkln7bn9nca08567iiuoirp3rdqy)<br>[prok50_kegg91](https://chalmersuniversity.box.com/shared/static/l6jf5sg135yhd3zjek7ssds6agw5gc8f) | prokaryota | cd-hit-v4.8.1<br>mafft-7.427<br>hmmer-3.2.1 | 100%<br>90%<br>50% | 90% |
|     87.1     | [euk100_kegg87](https://chalmersuniversity.box.com/shared/static/13x9tuuux0gkni0grw6fnhjdtziva4tp)<br>[euk90_kegg87](https://chalmersuniversity.box.com/shared/static/gv8boei9nrt5s1od7da0nrtqx18a1k3f)<br>[euk50_kegg87](https://chalmersuniversity.box.com/shared/static/f27ofcyu7s7xw1ftjrn864w3c0vgnksa) | eukaryota | cd-hit-v4.6.6<br>mafft-7.305<br>hmmer-3.1b2 | 100%<br>90%<br>50% | 90% |
|     87.1     | [prok100_kegg87](https://chalmersuniversity.box.com/shared/static/u8c7ljqnzzii7oxg6g36lp7cgtgwu4ci)<br>[prok90_kegg87](https://chalmersuniversity.box.com/shared/static/u3z7s31q5be4zqpmmsxgvfb0ye1x2lez)<br>[prok50_kegg87](https://chalmersuniversity.box.com/shared/static/rsug46hptvoy7hurooi6fsc1hz2f5b6v) | prokaryota | cd-hit-v4.6.6<br>mafft-7.305<br>hmmer-3.1b2 | 100%<br>90%<br>50% | 90% |
|     82.0     | [euk100_kegg82](http://biomet-toolbox.chalmers.se/tools/downloadable/files/euk100_kegg82.zip)<br>[euk90_kegg82](http://biomet-toolbox.chalmers.se/tools/downloadable/files/euk90_kegg82.zip)<br>[euk50_kegg82](http://biomet-toolbox.chalmers.se/tools/downloadable/files/euk50_kegg82.zip) | eukaryota | cd-hit-v4.6.6<br>mafft-7.305<br>hmmer-3.1b2 | 100%<br>90%<br>50% | 90% |
|     82.0     | [prok100_kegg82](http://biomet-toolbox.chalmers.se/tools/downloadable/files/prok100_kegg82.zip)<br>[prok90_kegg82](http://biomet-toolbox.chalmers.se/tools/downloadable/files/prok90_kegg82.zip)<br>[prok50_kegg82](http://biomet-toolbox.chalmers.se/tools/downloadable/files/prok50_kegg82.zip) | prokaryota | cd-hit-v4.6.6<br>mafft-7.305<br>hmmer-3.1b2 | 100%<br>90%<br>50% | 90% |
|     58.1     | [eukaryota](http://biomet-toolbox.chalmers.se/tools/downloadable/files/eukaryota.zip) | eukaryota | clustalw2<br>hmmer-2.3.2 | not applicable | not applicable |
|     58.1     | [prokaryota](http://biomet-toolbox.chalmers.se/tools/downloadable/files/prokaryota.zip) | prokaryota | clustalw2<br>hmmer-2.3.2 | not applicable | not applicable |

## Using KEGG FTP dump files in the model reconstruction from KEGG
The users who have their own KEGG FTP Subscription can use KEGG FTP dump files as input in `getKEGGModelForOrganism`. This provides an ability to reconstruct the model from the latest KEGG version available at the time while optimizing all the parameter settings in `getKEGGModelForOrganism` for the best result. The user should therefore firstly delete all `kegg***.mat` files from `RAVENdir/external/kegg` and put the following files into the same directory:
* `reaction`. Can be retrieved from `/kegg/ligand/reaction.tar.gz`.
* `reaction.lst`. Can be retrieved from `/kegg/ligand/reaction.tar.gz`.
* `reaction_mapformula.lst`. Can be retrieved from `/kegg/ligand/reaction.tar.gz`.
* `compound`. This file should be concatenated from the two source files. The first file is `compound` and can be retrieved from `/kegg/ligand/compound.tar.gz`. The second file is `glycan` and can be retrieved from `/kegg/ligand/glycan.tar.gz`.
* `compound.inchi`. Can be retrieved from `/kegg/ligand/compound.tar.gz`.
* `ko`. Can be retrieved from `/kegg/genes/ko.tar.gz`.
* `genes.pep`. This file should be concatenated from the two source files. The first file is `eukaryotes.pep` and can be retrieved from `/kegg/genes/fasta/eukaryotes.pep.gz`. The second file is `prokaryotes.pep` and can be retrieved from `/kegg/genes/fasta/prokaryotes.pep.gz`.
* `taxonomy`. Can be retrieved from `/kegg/genes/misc/taxonomy`.

Once all the files are in place, the user can immediately run `getKEGGModelForOrganism`.