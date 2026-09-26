
Windows 10 or 11 (x64). The decompilation and the recompiler are Linux programs,
so they run in WSL; the game itself is built with Visual Studio.

### 1. Install the tools

- [Git for Windows](https://git-scm.com/download/win).
- **Visual Studio 2022 or later** with the *Desktop development with C++*
  workload, which includes CMake and Ninja. The free *Build Tools for Visual
  Studio* edition is enough.
- **WSL with Ubuntu**: in an administrator PowerShell, `wsl --install -d Ubuntu`,
  then restart and finish Ubuntu's first-run setup. In the Ubuntu terminal,
  install the packages the decompilation and recompiler need:

  ```sh
  sudo apt update
  sudo apt install build-essential git python3 python3-venv binutils-mips-linux-gnu \
      cmake ninja-build clang
  ```

### 2. Clone the repository, with its submodules

In a Command Prompt, in the folder you want it in (for example `D:\Games`):

```bat
git clone --recursive https://github.com/sciaschi/CBFD-Recompiled.git
cd CBFD-Recompiled
```

The repository checks files out with LF line endings (see `.gitattributes`),
which the decompilation's compiler needs, whatever Git's `core.autocrlf` setting is.

### 3. Apply the patches to the tools

Still in the Command Prompt, in `CBFD-Recompiled`:

```bat
git -C tools/N64Recomp apply ../../recomp/n64recomp.patch
git -C tools/N64ModernRuntime apply ../../recomp/n64modernruntime.patch
git -C tools/rt64 apply ../../recomp/rt64.patch
```

### 4. Add your ROM

Copy your ROM to `conker\baserom.us.z64`.

### 5. Build the decompilation and recompile the game (in WSL)

Open the Ubuntu terminal and go to the same folder. Windows drives are under
`/mnt`, so `D:\Games\CBFD-Recompiled` is:

```sh
cd /mnt/d/Games/CBFD-Recompiled
```

Set up the Python packages once. Recent Ubuntu versions don't allow installing them
system-wide, so they go in a virtual environment:

```sh
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

Build the decompilation:

```sh
. .venv/bin/activate      # in every new terminal before building
cd conker
make extract              # checks the ROM and splits it into conker/assets/
make -C conker extract    # splits the game code
make -C conker -j8 NON_MATCHING=1
cd ..
```

This builds `conker/conker/build/conker.us.elf`. `NON_MATCHING=1` skips the check
that the rebuilt ROM is byte-for-byte identical to yours: the decompilation isn't
finished, and the recompiler uses your ROM's original code anyway.

Then build the recompiler and run it:

```sh
cmake -S tools/N64Recomp -B tools/N64Recomp/build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build tools/N64Recomp/build --target N64RecompCLI RSPRecomp RecompModTool
sh recomp/run.sh
```

`run.sh` writes the recompiled C code to `RecompiledFuncs/`, along with the symbol
files mods are built against.

### 6. Build the game (in the Command Prompt)

Back in the Command Prompt, in `CBFD-Recompiled`:

```bat
host\build_windows.cmd
```

The script finds Visual Studio, sets up the compiler environment and builds
`host\build-win\ConkerRecomp.exe` (see [Playing](#playing)).

### Updating

In the Command Prompt:

```bat
git pull
git submodule update --init --recursive
```

If the pull changed a patch in `recomp\`, reset that tool and apply its patch
again, for example for RT64:

```bat
git -C tools/rt64 reset --hard && git -C tools/rt64 clean -fd && git -C tools/rt64 apply ../../recomp/rt64.patch
```

Then run step 5 again in WSL and step 6 in the Command Prompt; they only rebuild
what changed. The game's build stops with "RecompiledFuncs/ is out of date" if
`recomp/run.sh` needs rerunning.
