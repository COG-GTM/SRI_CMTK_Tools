# cmtk

## README

This README is designed to be viewed on GitHub. See the following project files
for information:

  * [core/README.txt](core/README.txt) Main README
  * [core/CHANGELOG](core/CHANGELOG) Changes for each CMTK version
  * [core/LICENSE](core/LICENSE) See also [core/COPYING.txt](core/COPYING.txt)

## Getting CMTK

It is recommended that you use the binary builds available for download from 
the NITRC website. See https://www.nitrc.org/projects/cmtk/.

### Linux binary (x86_64)

The newest Linux binary on NITRC is CMTK 3.3.2 (this repository is 3.4.0). The
download page asks you to accept the license; the URL below includes that
acceptance. The tarball holds a `usr/local/` tree, and the `cmtk` wrapper
expects its tools in `/usr/local/lib/cmtk/bin`, so extract it at `/`. The tools
also need the FFTW runtime library. `--no-same-owner --no-overwrite-dir` keeps
existing system directories such as `/usr/local/bin` owned by root (the archive
records a non-root owner). On Ubuntu 24.04:

```bash
sudo apt-get update
sudo apt-get install -y curl libfftw3-double3
curl -fL -o CMTK-3.3.2-Linux-x86_64.tar.gz \
  "https://www.nitrc.org/frs/download.php/13194/CMTK-3.3.2-Linux-x86_64.tar.gz/?i_agree=1&download_now=1"
sudo tar --no-same-owner --no-overwrite-dir -xzf CMTK-3.3.2-Linux-x86_64.tar.gz -C /
cmtk registration --version   # prints 3.3.2
```

Run a tool as `cmtk <tool> [options]`. The wrapper shows `--help` through `man`,
so install `man-db` if your system lacks it.

### Building from source

Prerequisites: a C++ compiler, CMake and git. On Ubuntu 24.04:

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake git
git clone https://github.com/COG-GTM/SRI_CMTK_Tools.git
cd SRI_CMTK_Tools/core
mkdir build && cd build
cmake -DCMAKE_CXX_STANDARD=14 ..
make -j"$(nproc)"
sudo make install             # installs under /usr/local
cmtk registration --version   # prints 3.4.0
```

`-DCMAKE_CXX_STANDARD=14` is required with GCC 11 or newer: under their default
C++17 mode the build stops in `libs/IO` with `reference to 'byte' is ambiguous`.
Without installing, the tools are in `core/build/bin` (for example
`bin/registration --version`). Optional libraries such as FFTW
(`libfftw3-dev`) are picked up by CMake when installed; otherwise CMake prints a
warning and builds without them. Without FFTW the phantom tools
`detect_adni_phantom` and `detect_spheres_matched_filter` are not built, so
install `libfftw3-dev` before running `cmake` if you need them.

## Getting Help

If you have any trouble compiling or running CMTK, please write to the 
[CMTK User Forum](https://www.nitrc.org/forum/forum.php?forum_id=857).
