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
### 3.1 Create the following folders:
* C:\wisco_opensim\build
* C:\wisco_opensim\install
* C:\wisco_opensim\build-dependencies\coldet
* C:\wisco_opensim\build-dependencies\HDF5
* C:\wisco_opensim\install-dependencies\coldet
* C:\wisco_opensim\install-dependencies\HDF5

### 3.2 Install coldet
* Open CMAKE 
* Set Source: C:\wisco_opensim\source\dependencies\coldet
* Set Build: C:\wisco_opensim\build-dependencies\coldet
* Press 'Configure'
* Press 'Generate'
* Press 'Open Project' to open the Visual Studio Solution
* Right click on 'ALL_BUILD' and press 'Build'
* Right click on 'INSTALL' and press 'Build'
* Use drop down menu to change 'Debug' to 'RelWithDebugInfo'
* Right click on 'ALL_BUILD' and press 'Build'
* Right click on 'INSTALL' and press 'Build'
* Close Visual Studio

### 3.3 Install HDF5
* In CMAKE:
* Set Source: C:\wisco_opensim\source\dependencies\HDF5
* Set Build: C:\wisco_opensim\build-dependencies\HDF5
* Press 'Configure'
* Change the following settings:
 - CMAKE_INSTALL_PREFIX: C:\wisco_opensim\install-dependencies\HDF5
 - BUILD_SHARED_LIBS: OFF
* Press 'Generate'

* Install coldet
[[images/cmake_coldet.jpg]]
[[images/VS_coldet_build.jpg]]
[[images/VS_coldet_install.jpg]]

* Install HDF5 
## 4. Build WISCO_OpenSim
