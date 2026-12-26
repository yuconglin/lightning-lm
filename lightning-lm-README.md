# lightning-lm on Ubuntu 24.04 + ROS 2 Jazzy

This guide records the installation and build process we worked through
for `lightning-lm` on the desktop. It includes the final working
configuration, the extra setup steps, and the troubleshooting fixes that
were needed.

> **Scope:** These notes describe one specific machine and software
> combination. They are not a guarantee that every command is required
> on a clean machine. In particular, the CUDA, GPU, Pangolin, and
> TensorRT sections are hardware- and project-version-dependent.

## 1. Machine and software configuration

  -----------------------------------------------------------------------
  Component                           Configuration
  ----------------------------------- -----------------------------------
  Operating system                    Ubuntu 24.04 LTS (Noble)

  ROS 2                               Jazzy

  Python                              3.12

  Project                             `~/projects/lightning-lm`

  Project virtual environment         `~/projects/lightning-lm/.venv`

  GPU                                 NVIDIA GeForce GTX TITAN X, Maxwell

  GPU compute capability              5.2

  PyTorch observed in the environment `2.4.1+cu121`

  PyTorch CUDA runtime                12.1

  CUDA toolkit installed separately   `/usr/local/cuda-12.1/`

  NVIDIA driver observed during setup 580-series; `nvidia-smi` reported
                                      CUDA 13.0
  -----------------------------------------------------------------------

The CUDA version printed by `nvidia-smi` is the maximum CUDA version
supported by the installed driver. It is not necessarily the version of
the locally installed CUDA toolkit. Use `nvcc --version` to inspect the
toolkit compiler version and `torch.version.cuda` to inspect the CUDA
version used to build PyTorch.

## 2. Install ROS 2 Jazzy

Install ROS 2 Jazzy for Ubuntu 24.04 using the [official ROS 2 Jazzy
Ubuntu
instructions](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html).

For the desktop installation:

``` bash
sudo apt update
sudo apt install ros-jazzy-desktop
```

Source the ROS 2 environment:

``` bash
source /opt/ros/jazzy/setup.bash
```

Check that the ROS 2 command is available:

``` bash
ros2 --help
```

## 3. Install system build dependencies

Install common build tools:

``` bash
sudo apt update
sudo apt install build-essential cmake git pkg-config
```

A ROS 2 dependency encountered during the build was `pcl_conversions`.
On Jazzy, install the Jazzy package rather than the old ROS 1/Humble
package:

``` bash
sudo apt install ros-jazzy-pcl-conversions
```

This resolved the missing `pcl_conversions` dependency.

If the project provides an installation script such as `install_dep.sh`,
inspect it before running it. In this setup, an old ROS distribution
package name (`ros-humble-pcl-conversions`) was not appropriate for the
Jazzy environment. Replace obsolete ROS distribution names with the
corresponding Jazzy package names rather than installing packages from
another ROS release.

## 4. Install Pangolin from source

Pangolin was built and installed from source because the project needed
it and the required development setup was not available from the initial
system configuration.

One missing dependency encountered during the Pangolin build was
`libepoxy-dev`:

``` bash
sudo apt install libepoxy-dev
```

Then build and install Pangolin from its source checkout. The exact
Pangolin revision and CMake options should match the revision expected
by `lightning-lm`; record the revision used by your checkout rather than
assuming that the latest upstream version is always compatible.

A typical source build has this form:

``` bash
# From the directory where you keep third-party source checkouts:
git clone https://github.com/stevenlovegrove/Pangolin.git
cd Pangolin

mkdir -p build
cd build

cmake .. \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=/usr/local

cmake --build . -j"$(nproc)"
sudo cmake --install .
sudo ldconfig
```

If Pangolin is already checked out, do not clone it again. Use the
existing checkout and preserve the revision that was tested with the
project.

### 4.1 Make sure CMake can find Pangolin

After installing to `/usr/local`, verify that the installation is
visible:

``` bash
ls /usr/local/include
find /usr/local -iname '*Pangolin*' -o -iname '*pangolin*' | head
```

If CMake cannot locate Pangolin, inspect the package's CMake
configuration and the `lightning-lm` CMake lookup logic. Depending on
how Pangolin was installed, it may be necessary to add `/usr/local` to
the CMake prefix path:

``` bash
export CMAKE_PREFIX_PATH="/usr/local:${CMAKE_PREFIX_PATH}"
```

Do not add arbitrary Pangolin paths until checking where the
installation actually placed its CMake package files.

## 5. Set up the Python virtual environment

The project virtual environment is:

``` text
~/projects/lightning-lm/.venv
```

Create it if it does not exist:

``` bash
cd ~/projects/lightning-lm
python3 -m venv .venv
```

Activate it:

``` bash
source .venv/bin/activate
```

Upgrade pip:

``` bash
python -m pip install --upgrade pip
```

### 5.1 Python modules needed by the build

A build-time error reported a missing Python module named `em`. The fix
was to install `empy` inside the project virtual environment:

``` bash
python -m pip install empy
```

Other Python build modules that may be needed, depending on the packages
and build scripts enabled, include:

``` bash
python -m pip install pyyaml lark catkin-pkg setuptools
```

Install these only if they are missing or required by the project's
dependency instructions. Keep the packages in the project virtual
environment rather than mixing them into the system Python installation.

### 5.2 Important environment ordering

The source order that worked for this workspace was:

``` bash
cd ~/projects/lightning-lm

source /opt/ros/jazzy/setup.bash
source ~/projects/ros2_jazzy/install/local_setup.bash
source .venv/bin/activate
```

Source ROS before activating the virtual environment. Activating a
virtual environment can change Python package visibility and may
otherwise hide dependencies expected by ROS build tools.

## 6. CUDA and NVIDIA setup

CUDA setup required extra investigation because the driver, toolkit, and
PyTorch were using different CUDA version numbers.

### 6.1 Versions observed during setup

At different points, the machine showed:

``` text
nvidia-smi: Driver 580-series; CUDA capability reported as 13.0
nvcc: initially 10.1
PyTorch: 2.4.1+cu121
torch.version.cuda: 12.1
GPU: NVIDIA GeForce GTX TITAN X
Compute capability: 5.2
```

The CUDA 12.1 toolkit was subsequently installed under:

``` text
/usr/local/cuda-12.1/
```

The toolkit installer was run without replacing the NVIDIA driver. The
existing driver was retained.

### 6.2 Verify each CUDA component separately

``` bash
nvidia-smi
nvcc --version

python -c "import torch; print(torch.__version__); print(torch.version.cuda); print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0))"
```

Interpret the outputs separately:

-   `nvidia-smi` reports the installed driver and the CUDA level
    supported by that driver.
-   `nvcc --version` reports the locally selected CUDA toolkit compiler.
-   `torch.version.cuda` reports the CUDA version used to build the
    installed PyTorch package.

A mismatch in these version strings is not automatically an error. The
components must be compatible, but they do not need to print identical
versions.

### 6.3 Select CUDA 12.1 explicitly when needed

If CUDA 12.1 is installed under `/usr/local/cuda-12.1`, and the shell is
selecting another `nvcc`, set the environment explicitly:

``` bash
export CUDA_HOME=/usr/local/cuda-12.1
export PATH="$CUDA_HOME/bin:$PATH"
export LD_LIBRARY_PATH="$CUDA_HOME/lib64:${LD_LIBRARY_PATH}"
```

Verify:

``` bash
which nvcc
nvcc --version
```

To make these settings persistent, add them to `~/.bashrc` only if CUDA
12.1 should be the default toolkit for your other projects as well.

## 7. TensorRT and 3D Gaussian Splatting (3DGS)

The top-level project CMake configuration contains an option similar to:

``` cmake
option(ENABLE_3DGS
       "Enable 3D Gaussian Splatting mapping module (requires CUDA + LibTorch + TensorRT)"
       ON)
```

During setup, enabling 3DGS caused TensorRT-related build errors,
including:

-   Missing `NvInfer.h`.
-   TensorRT SDK/header discovery problems.
-   CUDA architecture incompatibility involving newer architecture
    targets.
-   A conflict between the TensorRT API level expected by the code and
    the capabilities of the GTX TITAN X.

The GTX TITAN X is a Maxwell GPU with compute capability 5.2. The 3DGS
code included a component requiring TensorRT 10 or newer, while TensorRT
10 does not support Maxwell GPUs. Installing only the Python TensorRT
package would not solve a C++ compile error for `NvInfer.h`; C++
compilation needs the TensorRT SDK headers and libraries.

For this machine, the working build configuration disabled 3DGS:

``` bash
-DENABLE_3DGS=OFF
```

Do not enable 3DGS on this GPU without first resolving the TensorRT and
GPU architecture compatibility constraints. A different GPU may require
a different CUDA architecture value and a compatible TensorRT SDK.

## 8. Fix the vendored Livox ROS 2 driver version

The vendored driver is located at:

``` text
thirdparty/livox_ros_driver/
```

Its `package.xml` declares:

``` xml
<name>livox_ros_driver2</name>
<version>1.0.0</version>
```

The CMake file had a second `project()` call that used
`LIVOX_ROS_DRIVER2_VERSION`, but the include that should have defined
that variable was commented out. This left the package version empty and
caused Python packaging to fail with an error similar to:

``` text
packaging.version.InvalidVersion: Invalid version: ''
```

The local fix was to replace:

``` cmake
project(${PROJECT_NAME} VERSION ${LIVOX_ROS_DRIVER2_VERSION} LANGUAGES CXX)
```

with:

``` cmake
project(livox_ros_driver2 VERSION 1.0.0 LANGUAGES CXX)
```

Keep the package name and version consistent with `package.xml`.

After changing the CMake file, remove the generated project build
directory so CMake does not reuse stale configuration:

``` bash
cd ~/projects/lightning-lm
rm -rf build/lightning
```

Then run the build again from the workspace root.

## 9. Build lightning-lm

From a fresh terminal, run:

``` bash
cd ~/projects/lightning-lm

source /opt/ros/jazzy/setup.bash
source .venv/bin/activate

colcon build \
  --cmake-args \
    -DENABLE_3DGS=OFF \
    -DCMAKE_CUDA_ARCHITECTURES=52
```

The build completed successfully with this configuration. The successful
summary observed during setup was:

``` text
Starting >>> lightning
Finished <<< lightning
Summary: 1 package finished
```

The `52` architecture value corresponds to the GTX TITAN X's compute
capability. The 3DGS module remains disabled because of the TensorRT
compatibility issue described above.

### 9.1 Verify the cached 3DGS option

If TensorRT sources are unexpectedly compiled, inspect the CMake cache:

``` bash
grep ENABLE_3DGS build/lightning/CMakeCache.txt
```

It should report:

``` text
ENABLE_3DGS:BOOL=OFF
```

If the cache contains an old value, remove the relevant build directory
and reconfigure.

## 10. Source the install space after building

After a successful build, source the workspace install setup before
using the built ROS 2 packages:

``` bash
cd ~/projects/lightning-lm
source install/local_setup.bash
```

For a new terminal, source the underlay, overlay, virtual environment,
and project install space in this order:

``` bash
source /opt/ros/jazzy/setup.bash
source ~/projects/lightning-lm/.venv/bin/activate
source ~/projects/lightning-lm/install/local_setup.bash
```

## 11. Subsequent build: short version

Once the machine is configured, the normal build procedure is:

``` bash
cd ~/projects/lightning-lm

source /opt/ros/jazzy/setup.bash
source .venv/bin/activate

colcon build \
  --cmake-args \
    -DENABLE_3DGS=OFF \
    -DCMAKE_CUDA_ARCHITECTURES=52
```

If the Livox CMake file or other CMake configuration changes, remove the
affected build directory before rebuilding. For a full clean rebuild,
remove the workspace build/install/log directories only when you are
prepared to rebuild all packages:

``` bash
rm -rf build install log
```

## 12. Troubleshooting checklist

### `ros-jazzy-pcl-conversions` is missing

``` bash
sudo apt update
sudo apt install ros-jazzy-pcl-conversions
```

Do not use a package name from another ROS distribution.

### Python build tool cannot import `em`

``` bash
source ~/projects/lightning-lm/.venv/bin/activate
python -m pip install empy
```

### Pangolin build reports missing `epoxy`

``` bash
sudo apt install libepoxy-dev
```

### CMake cannot find Pangolin

Check the actual installation prefix and, if appropriate, try:

``` bash
export CMAKE_PREFIX_PATH="/usr/local:${CMAKE_PREFIX_PATH}"
```

### Livox package version is empty

Check the second `project()` call in
`thirdparty/livox_ros_driver/CMakeLists.txt`. Ensure it uses the
explicit version `1.0.0`, then clear `build/lightning` and rebuild.

### TensorRT reports `NvInfer.h` missing

The C++ TensorRT SDK headers are not provided by merely installing a
Python package. Verify that a compatible TensorRT SDK is installed and
that its include and library paths are configured. On the GTX TITAN X
setup documented here, 3DGS was disabled instead.

### CUDA compiler version differs from `nvidia-smi`

Check all three independently:

``` bash
nvidia-smi
which nvcc
nvcc --version
python -c "import torch; print(torch.__version__, torch.version.cuda)"
```

If CUDA 12.1 is intended, ensure `CUDA_HOME`, `PATH`, and
`LD_LIBRARY_PATH` point to `/usr/local/cuda-12.1`.

## 13. References

-   [ROS 2 Jazzy installation on
    Ubuntu](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
-   [ROS 2 Jazzy documentation](https://docs.ros.org/en/jazzy/)
-   [Pangolin source
    repository](https://github.com/stevenlovegrove/Pangolin)
