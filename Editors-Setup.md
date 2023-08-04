
---
**ℹ️**
You can check the journal of the same page [here](https://pear-alphabet-f00.notion.site/Editors-Setup-2a78519fc05746cc81c65ce835b5f447?pvs=4)

---

---

⚠️ The following setup will not work if the UPmem variables are not set on your system.


---

## VS Code

For better illustration, clone the repository and open it using `vs code`.

```bash
# clone the repository
git clone git@github.com:BSC-PIM/UPmem-example.git

# open the first example using vs code
cd UPmem-example/exp-00
code . 
```

when you open a project using a `vs code`, a `setting.json` file will be added to `.vscode` directory.

(I push the .vscode for this example so it is not the default version)

The `setting.json` must look like this.

```json
{
    "C_Cpp.default.enableConfigurationSquiggles": false,
    "C_Cpp.default.includePath": [
        "${default}",
        "${UPMEM_HOME}/include/dpu/",
        "${UPMEM_HOME}/share/upmem/include/syslib",
        "${UPMEM_HOME}/share/upmem/include/stdlib" 
  ],
  "files.associations": {
      "stdlib.h": "c"
  }
  }
```

This setting will include the headers therefore, the syntax of SDK is recognizable by the editors. 

<aside>
⚠️ multiple configuration for different directories, is not allowed in vs code. The `syslib` and `stdlib` that are imported here can cause some errors in host application, however it is not a big deal, you can ignore it.

</aside>

## CLion

This IDE uses `CMake` instead of `Makefiles`. `CMake` is a program that simplifies `Makefile` commands. Underneath, the `CMake` text is converted to a `Makefile`. In recent versions, you can also open a `Makefile` as a project.

On opening the `exp_00/Makefile` as a project, you may encounter an error on compiling your code. The fixing process is not straightforward, but the final result is better than `vs code` because of the ability to have multiple configurations for different files.

Follow these steps:

1. Open a terminal and copy the output of this command:

```bash
dpu-pkg-config --cflags --libs dpu
```

2. replace the `dpu-pkg-config --cflags --libs dpu` in `HOST_FLAGS` of your `Makefile`.

my version after change: 

```bash
HOST_FLAGS := ${COMMON_FLAGS} -std=c11 -O3 -I/home/halfblood/upmem-sdk/include/dpu -L/home/halfblood/upmem-sdk/lib -ldpu -DNR_TASKLETS=${NR_TASKLETS} -DNR_DPUS=${NR_DPUS}
```

3. replace the `dpu-upmem-dpurte-clang` with `$(CC)` in `${DPU_TARGET}` rule.

rule after change:

```makefile
${DPU_TARGET}: ${CONF} ${DPU_SOURCES}
	$(CC) ${DPU_FLAGS} -o $@ ${DPU_SOURCES}
```

4. reload the `Makefile`. The files and headers must be recognizable after this. 
5. roll-back the change in step 3 but do not reload the `makefile`. 

If you make any changes to your makefile and reload it, the DPU files won't be included. Therefore, you must repeat steps 3 to 5 for each change.