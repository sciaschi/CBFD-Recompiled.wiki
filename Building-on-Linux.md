## Building on Linux

Tested on Ubuntu 24.04 (x86-64). You need a Vulkan driver: Mesa's, which most
distributions install by default, or NVIDIA's.

### 1. Install the packages

```sh
sudo apt update
sudo apt install build-essential git python3 python3-venv binutils-mips-linux-gnu \
    cmake ninja-build clang pkg-config libsdl2-dev libgtk-3-dev libfreetype-dev
```

### 2. Clone the repository, with its submodules

```sh
git clone --recursive https://github.com/sciaschi/CBFD-Recompiled.git
cd CBFD-Recompiled
```

All the following commands run from this folder.

### 3. Apply the patches to the tools

```sh
git -C tools/N64Recomp apply ../../recomp/n64recomp.patch
git -C tools/N64ModernRuntime apply ../../recomp/n64modernruntime.patch
git -C tools/rt64 apply ../../recomp/rt64.patch
```

### 4. Add your ROM

Copy your ROM to `conker/baserom.us.z64`.

### 5. Set up Python

The decompilation's tools need some Python packages. Recent Ubuntu versions don't
allow installing them system-wide, so they go in a virtual environment:

```sh
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

### 6. Build the decompilation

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

### 7. Recompile the game

```sh
cmake -S tools/N64Recomp -B tools/N64Recomp/build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build tools/N64Recomp/build --target N64RecompCLI RSPRecomp RecompModTool
sh recomp/run.sh
```

`run.sh` writes the recompiled C code to `RecompiledFuncs/`, along with the symbol
files mods are built against.

### 8. Build the game

```sh
cmake -S host -B host/build -G Ninja -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build host/build
```

Then run `host/build/ConkerRecomp` (see [Playing](#playing)).

### Updating

```sh
git pull
git submodule update --init --recursive
```

If the pull changed a patch in `recomp/`, reset that tool and apply its patch
again, for example for RT64:

```sh
git -C tools/rt64 reset --hard && git -C tools/rt64 clean -fd && git -C tools/rt64 apply ../../recomp/rt64.patch
```

Then run steps 6 to 8 again; they only rebuild what changed. The game's build
stops with "RecompiledFuncs/ is out of date" if `recomp/run.sh` needs rerunning.
