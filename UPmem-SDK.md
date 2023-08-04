---
**ℹ️**
You can check the journal of the same page [here](https://pear-alphabet-f00.notion.site/UPmem-SDK-db019215733347788a88d62c0a15cb60?pvs=4)

---

## UPmem SDK

The **UPmem** comes with a software development tool that not only helps you to program your **DPUs** but also emulate your application in case your system does not contain UPmem chips.

<aside>
⚠️ The following instructions are used in Ubuntu 22.04 and it may not work for other operation systems

</aside>

## Setup SDK

1. Download the SDK from UPmem

[UPMEM DPU SDK](https://sdk.upmem.com/)

There are 3 files for each ****OS****. I prefer to use the ******`tar`****** file because the `.deb` package installation comes with some errors for me. However, using `.deb` files can help a lot in configuring the editors and IDE in next steps.

```bash
# Download UPmem 2023.2.0 For Ubuntu 22.04
wget http://sdk-releases.upmem.com/2023.2.0/ubuntu_22.04/upmem-2023.2.0-Linux-x86_64.tar.gz
```

1. extract and source the configs

Extract the tar file using the following command.

```bash
# extract the tar file using tar
tar xvf upmem-2023.2.0-Linux-x86_64.tar.gz
# check if directory is created 
ls -d | grep "upmem-2023.0.0-Linux-x86"
# go to upmem dir
cd upmem-2023.0.0-Linux-x86
# take a look at UPmem files
ls
```

The `UPmem SDK` needs to set a few environment variables. For setting environment variables, `source` the `upmem_env.sh`. I add the `simulator` flag for the script to set the simulator background for the SDK.

```bash
# add enviorment variables
source upmem_env.sh simulator

# check env
env | grep "UPMEM_HOME" # the UPMEM_HOME is the location of  the upmem sdk
```

## Configuring Your System

Take a look at the script which you source in the setup section:

```bash
#!/bin/bash

SCRIPT_DIR="$(readlink -f "$(dirname "${BASH_SOURCE[0]:-${(%):-%x}}")")"

export UPMEM_HOME="${SCRIPT_DIR}"
echo "Setting UPMEM_HOME to ${UPMEM_HOME} and updating PATH/LD_LIBRARY_PATH/PYTHONPATH"
export LD_LIBRARY_PATH="${UPMEM_HOME}/lib${LD_LIBRARY_PATH+:$LD_LIBRARY_PATH}"
export PATH="${UPMEM_HOME}/bin:${PATH}"

PYTHON_RELATIVE_PATH=lib/python3/dist-packages

export PYTHONPATH="${UPMEM_HOME}/${PYTHON_RELATIVE_PATH}${PYTHONPATH+:$PYTHONPATH}"

_DEFAULT_BACKEND=$1

if [[ -n "${_DEFAULT_BACKEND}" ]];
then
    echo "Setting default backend to ${_DEFAULT_BACKEND} in UPMEM_PROFILE_BASE"
    export UPMEM_PROFILE_BASE=backend=${_DEFAULT_BACKEND}
fi
```

As you can see, the environment variables are set by using the `export` command. What `export` does is add these variables to the `process` that runs the source command. Therefore, the `PATH` and other variables do not change in other `processes`. For example, if you open another terminal and try to use the SDK commands, an error will occur.

The problem can be fixed by exporting the variable in `~/.bashrc`(non-login) or `~/.profile`.

The following setup is for non-login interactive shells.

1. Add the `UPMEM_HOME` to your `~/.bashrc`.

******************************After sourcing the `upmem_env.sh`,** run this command in the same terminal and copy the output of it.

```bash
env | grep UPMEM_HOME # copy the output
```

 2. then open a text editor. I use `nano` because it is per-installed and do not need any extra installation.

```bash
# open bashrc with nano
sudo nano ~/.bashrc
```

1. replace the `$$` with your clipboard `ctrl+ shift + v` and add this to the end of the file.

```bash
export $$ # here is my version as an example: 
					# export UPMEM_HOME /home/me/upmem-2023.0.0-Linux-x86
```

after exporting the `UPMEM_HOME` copy the following commands below it.

```bash
export LD_LIBRARY_PATH="${UPMEM_HOME}/lib${LD_LIBRARY_PATH+:$LD_LIBRARY_PATH}"
export PATH="${UPMEM_HOME}/bin:${PATH}"
PYTHON_RELATIVE_PATH=lib/python3/dist-packages
export PYTHONPATH="${UPMEM_HOME}/${PYTHON_RELATIVE_PATH}${PYTHONPATH+:$PYTHONPATH}"
export UPMEM_PROFILE_BASE=backend="simulator"
```

close the nano editor using `ctrl + X` and press `Yes` to update the `.bashrc` and source the `.bashrc` or restart your system.

```bash
# source 
source ./bashrc
# test 
printenv | grep -e LD -e UPMEM

```