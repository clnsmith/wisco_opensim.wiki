# Windows
## 1. Install Software
* Visual Studio 2015 (community or enterprise)
* CMake v3.4+ https://cmake.org/download/
* TortoiseGit https://tortoisegit.org/download/
* OpenSim 4.0 https://github.com/opensim-org/opensim-core

## 2. Get Source Code
* Either use git to clone this repository or download .zip file
[[images/clone_repo.JPG]]
* Put the repo in the following location C:\github\wisco_opensim\source

## 3. Build external libraries
wisco_opensim uses the following external libraries:
* `coldet` for collision detection (https://sourceforge.net/projects/coldet/)
* `HDF5` for generating binary .h5 data files (https://support.hdfgroup.org/HDF5/).  

### 3.1 Create the following folders:
* C:\github\wisco_opensim\build
* C:\github\wisco_opensim\install
* C:\github\wisco_opensim\build-dependencies\coldet
* C:\github\wisco_opensim\build-dependencies\HDF5
* C:\github\wisco_opensim\install-dependencies\coldet
* C:\github\wisco_opensim\install-dependencies\HDF5

### 3.2 Install coldet
* Open CMAKE
[[images/cmake_coldet.JPG]]
* Set Source: C:\github\wisco_opensim\source\dependencies\coldet
* Set Build: C:\github\wisco_opensim\build-dependencies\coldet
* Press 'Configure'
* Use the following settings:
  - CMAKE_INSTALL_PREFIX: C:\github\wisco_opensim\install-dependencies\coldet
* Press 'Generate'
* Press 'Open Project' to open the Visual Studio Solution
[[images/VS_coldet_build.JPG]]
* Right click on 'ALL_BUILD' and press 'Build'
[[images/VS_coldet_install.JPG]]
* Right click on 'INSTALL' and press 'Build'
[[VS_coldet_rel_debug.JPG]]
* Use drop down menu to change 'Debug' to 'RelWithDebugInfo'
* Right click on 'ALL_BUILD' and press 'Build'
* Right click on 'INSTALL' and press 'Build'
* Close Visual Studio

### 3.3 Install HDF5
* In CMAKE:
[[images/cmake_HDF5.JPG]]
* Set Source: C:\github\wisco_opensim\source\dependencies\HDF5
* Set Build: C:\github\wisco_opensim\build-dependencies\HDF5
* Press 'Configure'
* Use the following settings:
  - CMAKE_INSTALL_PREFIX: C:\github\wisco_opensim\install-dependencies\HDF5
  - BUILD_SHARED_LIBS: OFF
  - BUILD_CPP_LIB: ON
  - BUILD_HL_LIB: ON
* Press 'Generate'
* Press 'Open Project' to open Visual Studio Solution
* Right click on 'ALL_BUILD' and press 'Build'
* Right click on 'INSTALL' and press 'Build'
* Use drop down menu to change 'Debug' to 'RelWithDebugInfo'
* Right click on 'ALL_BUILD' and press 'Build'
* Right click on 'INSTALL' and press 'Build'
* Close Visual Studio

## 4. Build WISCO_OpenSim
* In CMAKE:
[[images/cmake_wisco_opensim.JPG]]
* Set Source: C:\github\wisco_opensim\source\
* Set Build: C:\github\wisco_opensim\build\
* Press 'Configure'
* Use the following settings:
  - CMAKE_INSTALL_PREFIX: C:\github\wisco_opensim\install
* Press 'Generate'
* Press 'Open Project' to open Visual Studio Solution

* Right click on 'ALL_BUILD' and press 'Build'
* Right click on 'INSTALL' and press 'Build'
* Use drop down menu to change 'Debug' to 'RelWithDebugInfo'
* Right click on 'ALL_BUILD' and press 'Build'
* Right click on 'INSTALL' and press 'Build'