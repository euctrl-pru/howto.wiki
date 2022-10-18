> [Wiki](Home) ▸ **Tools Installation and Setup (For Python)**

* [Prerequisites](#prerequisites)
   - [Developing on your computer](#developing-on-your-computer)
   - [Installing Environment Manager and IDE](#installing-environment-manager-and-ide)
   - [Environment variables](#environment-variable)

## Prerequisites
### Developing on your computer
Your computer has likely been activated with the default windows group policy applied. This should be changed to the Windows group policy "SP GG AppLocker ER Dev PC" if you are planning to program in R or Python. Please see that Rainer Koelle agrees with the elevation of group policy to enable you to program. If so please request the following to the IT support team either through [mail](mailto:IT.ServiceDesk@eurocontrol.int): 

>Dear IT Service Desk, 
>
>Given my work requirements the currently applied group policy (default) to my provided laptop is inadequate and I cannot fulfill my business requirements. I would like to request to change my group policy to SP GG AppLocker ER Dev PC (similarly as has been done for Quinten Goens, see ticket RITM0160163). 
> 
> The business reason: As a (data) analyst at DECMA/AIU/OPS I will be developing code in R, Python and SQL which perform the following purposes: Data processing, data cleaning, data visualizations, reporting, … To do this I will need to have a developer profile as I will need to be able to run these codes and use the necessary libraries. Please make a ticket for this to enable this. 
> 
> Kind regards, 
>
> Your name 

### Installing Environment Manager and IDE
Through the [IT Support Portal](https://eurocontrol.service-now.com/eupec/?id=index) you can install standard software. Upon selecting the software to be installed and finalizing the request the software will be automatically installed onto your PC within 1-2 hours.
For using Python in OPS you should request the following software to be installed:

**Programming toolbox**

* Visual Studio Code
* Anaconda

**Code versioning tools**

* SourceTree
* Git

### Environment Variables

Find the panel where to [edit the environment variable](https://github.com/euctrl-pru/dotfiles/wiki/PATH-setup#findeditenv)
Set or append to them as follows:

* Set `CONDA_ENVS_PATH` to
   - `C:\Users\<username>\dev\anaconda\envs\`  (create this folder is not existing).
* Set `CONDA_PKGS_PATH` to 
   - `C:\Users\<username>\dev\anaconda\pkgs\`  (create this folder is not existing).

## Packages
The package manager used for Python is anaconda. Create environments for all your projects. You can find a sheet sheet here on how to use Conda in the CLI: [Cheat Sheet](https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf) 

### Useful packages

**Pandas / Numpy / ...**

To install packages with pip or conda you need to have HTTPS and HTTP environment variables configured (see Installation and Setup (For R)). 

**[Traffic](https://github.com/xoolive/traffic)**

To install the traffic package take the following steps in the anaconda terminal. 
```bash
conda config --set channel_priority strict
conda config --add channels conda-forge
conda create -n traffic -c conda-forge python=3.9 traffic
```

To test whether the library works. The following should run without any errors in the anaconda terminal.

```bash
conda activate traffic
python
import traffic
```

To activate the created `traffic` environment in VS Code please do `CTRL+P` and type `Select: Python interpreter`. 

