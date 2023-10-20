# Required software
* A functional [MATLAB](https://mathworks.com/products/matlab.html) installation (version 2016b or later).
* Recommended: [Gurobi](#gurobi) as alternative [solver](#solvers).
* Optional: [COBRA Toolbox](#cobra-toolbox) for more simulation functions.
* Development: if new HMMs are to be trained from a KEGG FTP-dump on a Windows PC, it is required to have Windows Subsystem for Linux installed.

# Installation instructions
## Obtain RAVEN Toolbox
Use one of the three following ways to obtain RAVEN Toolbox: [advanced](#advanced) / [simpler](#simpler) / [simplest](#simplest).

Any problems you might encounter during installation (for instance non-working binaries when running `checkInstallation`) might be resolved by switching to the more advanced way of installing RAVEN.

### Advanced
* This approach is recommended, but requires `git` to be installed.
* In Terminal/Command Prompt, navigate to the desired installation directory and run the following Git command:
```bash
git clone --depth=1 https://github.com/SysBioChalmers/RAVEN.git
```
* Follow the [Install RAVEN in MATLAB](#install-raven-in-matlab) instructions below.

### Simpler
* Download the latest [release](https://github.com/SysBioChalmers/RAVEN/releases) of the RAVEN Toolbox.
* Extract the ZIP file to your favourite directory.
* Follow the [Install RAVEN in MATLAB](#install-raven-in-matlab) instructions below.

> #### Upgrade to latest RAVEN release
> * Close MATLAB.
> * First delete the complete `RAVEN` folder from your computer.
> * Optional: run `pathtool` to remove all mentions of the RAVEN folder and subfolders from the MATLAB path, and click `Save`. This prevents warning messages regarding non-existing paths when opening MATLAB anew.
> * Download the latest [release](https://github.com/SysBioChalmers/RAVEN/releases) of the RAVEN Toolbox.
> * Extract the ZIP file to your favourite directory.
> * Follow the [Install RAVEN in MATLAB](#install-raven-in-matlab) instructions below.

### Simplest
* Open [Add-Ons Explorer](https://se.mathworks.com/help/matlab/matlab_env/get-add-ons.html) in MATLAB: in the Home tab and the Environment section, click the Add-Ons icon.
* Search for `RAVEN Toolbox` and click `Add` -> `Add to MATLAB`.
* Follow the [Install RAVEN in MATLAB](#install-raven-in-matlab) instructions below.

> #### Upgrade RAVEN as MATLAB Add-On
> * In the Home tab, click on Help > Check for Updates.
> * Click on the Update button for RAVEN Toolbox.
> * If RAVEN Toolbox is not mentioned among the Updates, it might help to restart MATLAB.

## Install RAVEN in MATLAB
* If RAVEN was obtained via MATLAB Add-Ons Explorer (the "[simplest](#simplest)" approach), directly run in MATLAB:
```matlab
checkInstallation
```
* If RAVEN was cloned (the "[advanced](#advanced)" approach) or downloaded (the "[simpler](#simpler)" approach), first open MATLAB and run the following command, where `[location]` is the directory where the RAVEN files can be found:
```matlab
cd('[location]/RAVEN/installation'))
checkInstallation
```
  
  
* `checkInstallation` installs and tests general functioning of RAVEN. It recognises which solvers are installed and sets the default [solver](#solvers) (if possible `gurobi`, otherwise `glpk`).
* The default RAVEN solver can be changed any time with: `setRavenSolver('solverName')`, where `'solverName'` can be either `'gurobi'`, `'glpk'` or `'cobra'`.
* `checkInstallation` also tests various programs that are distributed with RAVEN (BLAST+, DIAMOND, HMMER). Correct functioning of these programs generally are required for making models from homology (BLAST+, DIAMOND) or making models from KEGG (HMMER). If the tests of these programs fail, they need to be re-compiled from their corresponding source codes. See the documentation for the corresponding software for more details.
* If you plan to train HMMs based on a KEGG FTP-dump (which is rarely done, as we already distribute these for you), you should run `checkInstallation(true)` to also test the CD-HIT and MAFFT binaries. If you run MATLAB on Windows, you should have Windows Subsystem for Linux installed.

# Optional software
## Solvers
RAVEN can function with various solvers. Gurobi is recommended, but other solvers might be suitable to fit different requirements:

| Solver | FBA (solveLP) | MILPs (fillGaps, tINIT) | Relative speed (FBA) | License | Distributed with RAVEN | Installation | Comments |
|:------:|:-------------:|:-----------------------:|:--------------------:|:-------:|:----------------------:|:------------:|:--------:|
| gurobi |     Yes       |         Yes             |  3x                  | Commercial  |       No           | [Instructions](#gurobi). | Free academic license available. Recommended alternative. | 
|  glpk  |     Yes       |          No             |  1x                  | Open-source |       Yes          |   n/a        | Default alternative. | 
| soplex |     Yes       |         Yes             |  0.5x                | Open-source | Yes (Windows only) | [SCIP Optimization Suite](https://scipopt.org/index.php#download). Location of SoPlex binary should be added to the system PATH. | 
| cobra  |     Yes       |          ?              |  ?                   |  ?          |       No           | [Instructions](#cobra-toolbox). | Exact details depend which solver was enabled in COBRA Toolbox. | 

* The open-source [GLPK](https://www.gnu.org/software/glpk/) solver is already distributed with RAVEN. This works well for solving LPs (e.g. "standard" flux balance analysis), but is not well-suited to solve MILP (e.g. with `fillGaps` or `tINIT`).
* Alternatively, especially for solving MILPs, you can install [Gurobi Optimizer](http://www.gurobi.com/downloads/gurobi-optimizer) (version 7.5 or higher), for which an academic license is available [here](https://www.gurobi.com/downloads/end-user-license-agreement-academic/).
* The open-source [SoPlex](https://soplex.zib.de/) solver allows for solving with "[iterative refinement](https://en.wikipedia.org/wiki/Iterative_refinement)", which prevents solution instability due to rounding errors, which can be a concern if the fluxes in a solution range across many orders of magnitude.
* If the user has [the COBRA Toolbox](https://github.com/opencobra/cobratoolbox) [installed](#cobra-toolbox), one can use the default COBRA solver (set be `changeCobraSolver`).

### Gurobi
* [Download](https://www.gurobi.com/products/gurobi-optimizer/) and install Gurobi v7.5+ to your favourite location.
* Make sure you [retrieve and setup](https://www.gurobi.com/documentation/10.0/quickstart_windows/retrieving_and_setting_up_.html) your Gurobi License. If suitable, [academic license](https://www.gurobi.com/downloads/end-user-license-agreement-academic/) are offered for free.
*  Pay attention at what location the license file is stored, the default location is [recommended](https://support.gurobi.com/hc/en-us/articles/360013417211-Where-do-I-place-the-Gurobi-license-file-gurobi-lic-).
*  To install Gurobi in MATLAB, follow the instructions for [Windows](https://www.gurobi.com/documentation/10.0/quickstart_windows/matlab_setting_up_grb_for_.html), [Mac](https://www.gurobi.com/documentation/10.0/quickstart_mac/matlab_setting_up_grb_for_.html) or [Unix](https://www.gurobi.com/documentation/10.0/quickstart_linux/matlab_setting_up_grb_for_.html).
*  Make sure that MATLAB remembers the Gurobi installation for next time, by running `savepath`.

## COBRA Toolbox
*  To gain access to functions from the COBRA Toolbox and/or use whatever solver was setup in COBRA Toolbox, follow installation instructions provided [here](https://opencobra.github.io/cobratoolbox/latest/installation.html).
*  To use COBRA-specific functions on a model, you are advised to first change the model into COBRA-format, using `modelCobra=ravenCobraWrapper(model)`.
*  To use COBRA-specified solvers (e.g. open-source GLPK solver), configure COBRA and RAVEN with the following commands:

```matlab
changeCobraSolver('glpk')
setRavenSolver('cobra')
```