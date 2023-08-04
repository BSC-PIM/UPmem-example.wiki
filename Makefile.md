---
**ℹ️**
You can check the journal of the same page [here](https://pear-alphabet-f00.notion.site/Makefile-4b89d5acbbf7421cb791947ca7f31630?pvs=4)

---


### Step By Step Explanation

The compilers that are used by host files and dpu files, are different. The host app can be compiled using `gcc`, or `Clang` compiler. However, the dpu files are compiled by a extend version of `LLVM` compiler. Check UPmem github for more info.

In this page we are going to create a simple `Makefile` that can be usable for varieties of dpu/host apps. 

#### Program Structure

The basic structure of UPmem apps, looks like this:

App

├── Host

  └──── host.c

├── DPU

   └──── dpu.c

└── COMMON

   └────── common.h

#### Variable Definition

The following lines are for finding each directory files and setting dpu and tasklets number. 

```makefile
DPU_DIR := dpu # dpu dir
HOST_DIR := host # host dir
BUILDDIR ?= build # build dir (if not defined by user)
NR_TASKLETS ?= 1 # number of tasklet (if not defined by user)
NR_DPUS ?= 1 #number of DPUS (if not defined by user)

# method for creating a name for .conf file (contains app setup)
define conf_filename 
	${BUILDDIR}/.NR_DPUS_$(1)_NR_TASKLETS_$(2).conf
endef

# call conf_filename method get a conf file name with desired config
CONF := $(call conf_filename,${NR_DPUS},${NR_TASKLETS})

HOST_TARGET := ${BUILDDIR}/host # host target
DPU_TARGET := ${BUILDDIR}/dpu # dpu target

COMMON_INCLUDES := common # common headers among dpu and host
HOST_SOURCES := $(wildcard ${HOST_DIR}/*.c) # all the host files
DPU_SOURCES := $(wildcard ${DPU_DIR}/*.c) # all the dpu files

# using a sub shell for creating a build directory
__dirs := $(shell mkdir -p ${BUILDDIR})
```

The following lines define the compilation flags.

```makefile
# include common headers and add warning flags to compiler
COMMON_FLAGS := -Wall -Wextra -Werror -g -I${COMMON_INCLUDES} 

# add O3 optimizer
DPU_FLAGS := ${COMMON_FLAGS} -O3 -DNR_TASKLETS=${NR_TASKLETS}

# using dpu-pkg-config script for linking the dpu lib and headers + define tasklet and dpu number (NOT NECCESSARY)
HOST_FLAGS := ${COMMON_FLAGS} `dpu-pkg-config --cflags --libs dpu` -DNR_TASKLETS=${NR_TASKLETS} -DNR_DPUS=${NR_DPUS}
```

#### Rules

Here are the basic `rules`:

```makefile
# conf rule is for creating a .conf file 
${CONF}:
	$(RM) $(call conf_filename,*,*)
	touch ${CONF}
```

```makefile
# DPU Target needs all the dpu sources, conf and common files to be available
${DPU_TARGET}: ${DPU_SOURCES} ${COMMON_INCLUDES} ${CONF}
	# compile the dpu files 
	dpu-upmem-dpurte-clang ${DPU_FLAGS} -o $@ ${DPU_SOURCES}
```

```makefile
# Host target needs all the host sources, conf and common files to available 
${HOST_TARGET}: ${HOST_SOURCES} ${COMMON_INCLUDES} ${CONF}
	# compile the host files using makefile default compiler of shell
	$(CC) -o $@ ${HOST_SOURCES} -std=c11 -O3 ${HOST_FLAGS}
```

and finally a test rule

```makefile
# test needs the targets to be available
test: ${HOST_TARGET} ${DPU_TARGET}
	# run the host app
	./${HOST_TARGET}
```

### Makefile Template

Complete version of template:

```makefile
DPU_DIR := dpu
HOST_DIR := host
BUILDDIR ?= build
NR_TASKLETS ?= 1
NR_DPUS ?= 1

SHELL:=/bin/bash

define conf_filename
	${BUILDDIR}/.NR_DPUS_$(1)_NR_TASKLETS_$(2).conf
endef

CONF := $(call conf_filename,${NR_DPUS},${NR_TASKLETS})

HOST_TARGET := ${BUILDDIR}/host
DPU_TARGET := ${BUILDDIR}/dpu

COMMON_INCLUDES := common
HOST_SOURCES := $(wildcard ${HOST_DIR}/*.c)
DPU_SOURCES := $(wildcard ${DPU_DIR}/*.c)

.PHONY: all clean test

__dirs := $(shell mkdir -p ${BUILDDIR})

COMMON_FLAGS := -Wall -Wextra -Werror -g -I${COMMON_INCLUDES}
DPU_FLAGS := ${COMMON_FLAGS} -O2 -DNR_TASKLETS=${NR_TASKLETS}
HOST_FLAGS := ${COMMON_FLAGS} `dpu-pkg-config --cflags --libs dpu` -DNR_TASKLETS=${NR_TASKLETS} -DNR_DPUS=${NR_DPUS}

all: ${DPU_TARGET} ${HOST_TARGET}

${CONF}:
	$(RM) $(call conf_filename,*,*)
	touch ${CONF}

${DPU_TARGET}: ${DPU_SOURCES} ${COMMON_INCLUDES} ${CONF}
	dpu-upmem-dpurte-clang ${DPU_FLAGS} -o $@ ${DPU_SOURCES}

${HOST_TARGET}: ${HOST_SOURCES} ${COMMON_INCLUDES} ${CONF}
	$(CC) -o $@ ${HOST_SOURCES} -std=c11 -O3 ${HOST_FLAGS}

clean:
	$(RM) -r $(BUILDDIR)

test: ${HOST_TARGET} ${DPU_TARGET}
	./${HOST_TARGET}
```