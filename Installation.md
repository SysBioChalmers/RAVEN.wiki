[Required software](#required-software) # [Installation instructions](#installation-instructions) # [Optional software](#optional-software) ([Solvers](#solvers) | [COBRA Toolbox](#cobra-toolbox)) # [Uninstall](#uninstall)

# Required software
* A functional [MATLAB](https://mathworks.com/products/matlab.html) installation (version 2016b or later).
* Recommended: [Gurobi](#gurobi) as alternative [solver](#solvers).
* Optional: [COBRA Toolbox](#cobra-toolbox) for more simulation functions.
* Development: if new HMMs are to be trained from a KEGG FTP-dump on a Windows PC, it is required to have Windows Subsystem for Linux installed.

# Installation instructions
## Obtain RAVEN Toolbox
Use one of the three following ways to obtain RAVEN Toolbox: [easy](#easy) / [medium](#medium) / [advanced](#advanced).

### Easy
* Open [Add-Ons Explorer](https://se.mathworks.com/help/matlab/matlab_env/get-add-ons.html) in MATLAB: in the Home tab and the Environment section, click the Add-Ons icon.
* Search for `RAVEN Toolbox` and click `Add` -> `Add to MATLAB`.
* Follow the [Install RAVEN in MATLAB](#install-raven-in-matlab) instructions below.
  * If RAVEN commands are not recognized, you might need to enable it by running `matlab.addons.enableAddon("RAVEN")`.

> ### Upgrade RAVEN after Easy installation
> * In the Home tab, click on Help > Check for Updates.
> * Click on the Update button for RAVEN Toolbox.
> * If RAVEN Toolbox is not mentioned among the Updates, it might help to restart MATLAB.
> * Follow the [Install RAVEN in MATLAB](#install-raven-in-matlab) instructions below.

### Medium
* Download the latest [release](https://github.com/SysBioChalmers/RAVEN/releases) of the RAVEN Toolbox.
* Extract the ZIP file to your favourite directory.
* Follow the [Install RAVEN in MATLAB](#install-raven-in-matlab) instructions below.

> ### Upgrade RAVEN after Medium installation
> * Close MATLAB.
> * First delete the complete `RAVEN` folder from your computer.
> * Optional: run `pathtool` to remove all mentions of the RAVEN folder and subfolders from the MATLAB path, and click `Save`. This prevents warning messages regarding non-existing paths when opening MATLAB anew.
> * Download the latest [release](https://github.com/SysBioChalmers/RAVEN/releases) of the RAVEN Toolbox.
> * Extract the ZIP file to your favourite directory.
> * Follow the [Install RAVEN in MATLAB](#install-raven-in-matlab) instructions below.

### Advanced
* This approach is recommended, but requires `git` to be installed.
* In Terminal/Command Prompt, navigate to the desired installation directory and run the following Git command:
```bash
git clone --depth=1 https://github.com/SysBioChalmers/RAVEN.git
```
* Follow the [Install RAVEN in MATLAB](#install-raven-in-matlab) instructions below.

> ### Upgrade RAVEN after Advanced installation
> * Close MATLAB.
> * Through your usual git routines, pull and checkout the latest commit on the `main` branch.
> * Follow the [Install RAVEN in MATLAB](#install-raven-in-matlab) instructions below.

## Install RAVEN in MATLAB
* If RAVEN was obtained via MATLAB [Add-Ons Explorer](https://se.mathworks.com/help/matlab/matlab_env/get-add-ons.html) (the "[easy](#easy)" approach), directly run in MATLAB:
```matlab
checkInstallation
```
* If RAVEN was cloned (the "[advanced](#advanced)" approach) or downloaded (the "[medium](#medium)" approach), first open MATLAB and run the following command, where `[location]` is the directory where the RAVEN files can be found:
```matlab
cd('[location]/RAVEN/installation'))
checkInstallation
```
  
* `checkInstallation` installs and tests general functioning of RAVEN. It recognises which solvers are installed and sets the default [solver](#solvers) (if possible `gurobi`, otherwise `glpk`).
* The default [RAVEN solver](#solvers) can be changed any time with: `setRavenSolver('solverName')`, where `'solverName'` can be either `'gurobi'`, `'glpk'`, `'soplex'` or `'cobra'`.
* `checkInstallation` also tests various programs that are distributed with RAVEN (BLAST+, DIAMOND, HMMER). Correct functioning of these programs generally are required for making models from homology (BLAST+, DIAMOND) or making models from KEGG (HMMER). If the tests of these programs fail, they need to be re-compiled from their corresponding source codes. See the documentation for the corresponding software for more details.
* If you plan to train HMMs based on a KEGG FTP-dump (which is rarely done, as we already distribute these for you), you should run `checkInstallation(true)` to also test the CD-HIT and MAFFT binaries. If you run MATLAB on Windows, you should have Windows Subsystem for Linux installed.
* If `checkInstallation` reports **Fail** at `Save MATLAB path`, MATLAB could not write to `pathdef.m` — typically on a shared or managed installation where you have no administrator rights. RAVEN would then have to be added to the path again in every new MATLAB session. To make it persistent without those rights, run:
```matlab
addRavenToUserPath
```
  This writes a `startup.m` in your [userpath](https://se.mathworks.com/help/matlab/ref/userpath.html), which MATLAB runs automatically at every start, adding RAVEN and its subdirectories to the path. An existing `startup.m` is overwritten by default; to keep its contents and append the RAVEN paths instead, use `addRavenToUserPath('overwrite', false)`.

# Optional software
## Solvers
RAVEN can function with various solvers. Gurobi is recommended, but other solvers might be suitable to fit different requirements:

| Solver | FBA<sup>1</sup> | MILPs<sup>2</sup>  | Speed<sup>1</sup> | License | Installation | Comments |
|:-------|:----------------|:-------------------|:------------------|:--------|:-------------|:---------|
|  glpk  |     Yes         |         No         |  1x               | Open&#x2011;source | RAVEN built-in. | Default alternative. | 
| scip |     Yes         |         Yes        |  0.33x            | Open&#x2011;source | Win: RAVEN built-in. Mac/Linux: [SCIP](https://github.com/scipopt/MatlabSCIPInterface). | Not enabled by default. On Windows, run `setRavenSolver('scip')` to download and install the required pre-compiled files.
| gurobi |     Yes         |         Yes        |  4.2x             | Commercial  | [Instructions](#gurobi). | Free academic license available. Recommended alternative. | 
| cobra  |     Yes         |          ?         |  ?                |  ?          | [Instructions](#cobra-toolbox). | Exact details depend which solver was enabled in COBRA Toolbox with `changeCobraSolver`. | 

<sup>1</sup> When running `solveLP`.  
<sup>2</sup> When running `fillGaps` or `tINIT`.
### Gurobi
* [Download](https://www.gurobi.com/products/gurobi-optimizer/) and install Gurobi v7.5+ to your favourite location.
* Make sure you [retrieve and setup](https://support.gurobi.com/hc/en-us/articles/12872879801105-How-do-I-retrieve-and-set-up-a-Gurobi-license) your Gurobi License. If suitable, [academic license](https://www.gurobi.com/downloads/end-user-license-agreement-academic/) are offered for free.
*  Pay attention at what location the license file is stored, the default location is [recommended](https://support.gurobi.com/hc/en-us/articles/360013417211-Where-do-I-place-the-Gurobi-license-file-gurobi-lic-).
*  To install Gurobi in MATLAB, follow the [instructions](https://support.gurobi.com/hc/en-us/articles/4533938303505-How-do-I-install-Gurobi-for-Matlab).
*  Make sure that MATLAB remembers the Gurobi installation for next time, by running `savepath`.

## COBRA Toolbox
*  To gain access to functions from the COBRA Toolbox and/or use whatever solver was setup in COBRA Toolbox, follow installation instructions provided [here](https://opencobra.github.io/cobratoolbox/latest/installation.html).
*  To use COBRA-specific functions on a model, you are advised to first change the model into COBRA-format, using `modelCobra=ravenCobraWrapper(model)`.
*  To use COBRA-specified solvers (e.g. open-source GLPK solver), configure COBRA and RAVEN with the following commands:

```matlab
changeCobraSolver('glpk')
setRavenSolver('cobra')
```

# Uninstall
How to uninstall / remove RAVEN depends on how it was [installed](#installation-instructions):

### Easy
* Uninstall RAVEN via the [Add-Ons Explorer](https://se.mathworks.com/help/matlab/matlab_env/get-add-ons.html). This should automatically remove RAVEN from the MATLAB path.
* To confirm that RAVEN has been removed, if you run `removeRavenFromPath` it should return: `Unrecognized function or variable 'removeRavenFromPath'.`

### Medium or Advanced
* Run `which removeRavenFromPath` and note down the path where RAVEN is installed.
* Run `removeRavenFromPath` to remove all mentions to RAVEN from the MATLAB path.
  * You may want to repeat this step, to confirm that it has succeeded.
* In your computer's file manager, remove the RAVEN folder and all its content.
