## Installation
### Required Software
* A functional [MATLAB](mathworks.com/products/matlab.html) installation (version 2016b or later)

### Dependencies
* [libSBML MATLAB API](https://sourceforge.net/projects/sbml/files/libsbml/5.17.0/stable/MATLAB%20interface/) (version 5.17 is recommended), which is utilised for importing and exporting GEMs in SBML format. Note: not needed if [the COBRA Toolbox](https://github.com/opencobra/cobratoolbox) is installed
* At least one solver for linear programming:
  * Preferred: [Gurobi Optimizer](http://www.gurobi.com/downloads/gurobi-optimizer) (version 7.5 or higher), academic license is available [here](https://www.gurobi.com/downloads/end-user-license-agreement-academic/)
  * Alternative/legacy: [MOSEK](https://www.mosek.com/downloads/list/7/) (version 7 only), academic license is available [here](https://www.mosek.com/products/academic-licenses/)
  * If the user has [the COBRA Toolbox](https://github.com/opencobra/cobratoolbox) installed, it is possible to use the default COBRA solver (the one which is set by _changeCobraSolver_)


### Installation Instructions
#### The RAVEN Toolbox
Obtain the RAVEN Toolbox in one of the following ways:
* In Terminal/Command Prompt, navigate to the desired installation directory and run the following Git command:
```bash
git clone --depth=1 https://github.com/SysBioChalmers/RAVEN.git
```
* Alternatively, download the latest [release](https://github.com/SysBioChalmers/RAVEN/releases) of the RAVEN Toolbox and extract to your favourite directory.

Once extracted, ensure that all other software dependencies (e.g. libSBML, Gurobi) are installed (see above for [list](#dependencies), below for [instructions](#libSBML). Then, open MATLAB and run the following command:
```matlab
cd('[location]/RAVEN/installation'))
checkInstallation
```
where ```[location]``` is the directory where you installed RAVEN.

This function checks the functionality for libSBML MATLAB API and solver software. It automatically recognises which solvers are installed and sets the first functional solver as the default RAVEN solver. The default RAVEN solver be changed any time by typing in Matlab:

```matlab
setRavenSolver('solverName')
```

Available solver names are ```gurobi```, ```mosek``` and ```cobra```.

In Unix-based systems _checkInstallation_ also checks the consistency of external binary programs. If these binaries are broken, they need to be re-compiled from their corresponding source codes. See the documentation for the corresponding software for more details.

#### libSBML
1. Download libSBML from the link [above](#dependencies) and install to your favourite directory.
2. In MATLAB, run the following command:

```matlab
addpath('[location]/libSBML-5.x.0-matlab')
savepath
```

where ```[location]``` is where you installed libSBML and ```5.x.0``` is your libSBML version.

#### Gurobi
1. Download from the link [above](#dependencies) and install Gurobi to your favourite location.
2. Make sure you obtained a [license](https://user.gurobi.com/download/licenses/free-academic) following instructions for [Windows](https://www.gurobi.com/documentation/7.5/quickstart_windows/retrieving_and_setting_up_.html), [Mac](https://www.gurobi.com/documentation/7.5/quickstart_mac/retrieving_and_setting_up_.html) or [Unix](https://www.gurobi.com/documentation/7.5/quickstart_linux/retrieving_and_setting_up_.html).
3. To install Gurobi in MATLAB, follow the instructions for [Windows](https://www.gurobi.com/documentation/7.5/quickstart_windows/matlab_setting_up_gurobi_f.html), [Mac](https://www.gurobi.com/documentation/7.5/quickstart_mac/matlab_setting_up_gurobi_f.html) or [Unix](https://www.gurobi.com/documentation/7.5/matlab_setting_up_gurobi_f.html).
4. Make sure that MATLAB remembers the Gurobi installation for next time, by running the following command: 

```matlab
savepath
```

#### Mosek
1. Download from the link [above](#dependencies) and install Mosek to your favourite location.
2. Make sure you obtained a [license](https://www.mosek.com/products/academic-licenses/) following [these instructions](https://docs.mosek.com/8.0/install/installation.html#setting-up-the-license).
3. To install Mosek in MATLAB, follow [instructions](https://docs.mosek.com/8.0/toolbox/installation.html#id1). Note: the documentation mentions version 8, but RAVEN only works with version 7 of Mosek.
4. Make sure that MATLAB remembers the Mosek installation for next time, by running the following command: 

```matlab
savepath
```

#### The COBRA Toolbox
1. To gain access to functions from the COBRA Toolbox, follow installation instructions provided [here](https://opencobra.github.io/cobratoolbox/latest/installation.html).
2. To use COBRA-specified solvers (e.g. open-source GLPK solver), configure COBRA and RAVEN with the following commands:

```matlab
changeCobraSolver('glpk')
setRavenSolver('cobra')
```