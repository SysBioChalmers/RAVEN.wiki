## Databases

RAVEN versions are bundled and compatible with particular KEGG and MetaCyc releases. It is not recommended to alter versions of these databases as the user may encounter unforeseen issues. If the user has KEGG FTP subscription and indends to use the up-to-date KEGG release, contact [Eduard Kerkhoven](https://github.com/edkerk) for the further instructions. RAVEN also contains The Human Metabolic Reaction (HMR) genome-scale metabolic model in MAT format.

| RAVEN version | KEGG Release | MetaCyc version | HMR version |
|:-------------:|:------------:|:---------------:|:---------------:|
|  v1.00 - v1.9.0 |     58.1     |  not included   |  not included   |
|	 v1.9.1     |      80.0*   |  not included   |  not included   |
|  v2.00-alpha  |     82.0     |  not included   |  not included   |
|  v2.00-rc.1   |     82.0     |      v21.0      |  v2.00   |
|  v2.00-rc.1.1 - v2.0.2   |     82.0     |      v21.0      |  v2.00   |
|  v2.0.3 - v2.0.4    |     87.1     |      v21.0      |  v2.00   |
|  v2.1.0 - v2.2.1   |     87.1     |      v22.5      |  v2.00   |
|  v2.2.2   |     87.1     |      v22.5      |  removed, now included in [separate repository](https://github.com/SysBioChalmers/Human-GEM) |
|  TBA   |     91.0     |      TBA      |  removed, now included in [separate repository](https://github.com/SysBioChalmers/Human-GEM) |

\* - pre-trained HMMs are not available to download due to incomplete information used to generate KEGG *.mat files