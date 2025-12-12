> [Wiki](Home) ▸ **Configuring OpenStudio Application Build Environments**

## Up to date demonstration

You should refer to BUILDING.md at root

* [BUILDING.md](https://github.com/openstudiocoalition/OpenStudioApplication/blob/develop/BUILDING.md)
* The [app_build.yml](https://github.com/openstudiocoalition/OpenStudioApplication/blob/develop/.github/workflows/app_build.yml) Github Actions workflow


## Contents

**Building OpenStudio Application**:
- [Windows](#windows)
- [Linux](#linux)
- [Mac](#mac)

**Advanced**: [Building OpenStudio Application Dependencies](#openstudio-dependencies)
- [Build Qt](#build-qt)

<h1> OpenStudio Application </h1>

This is the fastest, most reliable method of getting a working OpenStudio build.  These instructions assume that you have successfully [cloned the OpenStudio Application repository](https://github.com/NREL/OpenStudioApplication/wiki/OpenStudio-Application-and-Initial-Setup) already. For these instructions we will refer to the root of the OpenStudio checkout as `.`.

## Dependencies

### Conan

We are now using [conan](https://conan.io/) to manage build dependencies. To install conan you need to install python (install version 3 or greater) and `pip install conan` or `sudo pip install conan`, and make sure that your python bin dir is in your path. After that the rest of it should be automatic.

Information on maintaining conan packages for OpenStudio is in [conan-openstudio-ruby](https://github.com/NREL/conan-openstudio-ruby/). The NREL OpenStudio packages are distributed through (bintray)[https://bintray.com/commercialbuilding/nrel].

#### Qt

We are no longer downloading Qt via CMake, and you will need to install Qt 6.5.2 manually via the [online installer](https://www.qt.io/download-qt-installer) or via an automated tool such as [aqtinstall](https://github.com/miurahr/aqtinstall) (Note that by using this tool, you agree to the Qt License agreement).

**Using the Online Installer**:

Install the open source edition of Qt via the [online installer](https://www.qt.io/download-qt-installer). You will need to register for a free account on Qt's website too.

In the installer: make sure to select Qt 6.5.2 with the "Desktop XXX 64 bit" (eg: msvc, gcc) + "Qt WebEngine" + +"Qt Positioning" + "Qt 5 Compatibility Module" at least. While you're at it, under "Developer and Designer Tools", tick the "Qt Installer Framework 4.6" (or whichever version is current) so you can build installer packages. 

**Using aqtinstall**:

The best source for `aqtinstall` is the Github Actions workflow we use (cf [app_build.yml](https://github.com/openstudiocoalition/OpenStudioApplication/blob/develop/.github/workflows/app_build.yml#L480)), but as an example for windows:

```
cd C:\src\OpenStudioApplication
pip3 install aqtinstall
aqt install --outputdir ./build/Qt-install/ 6.5.2 windows desktop win64_msvc2019_64 -m qtwebchannel qtwebengine qtwebview qt5compat qtpositioning
```


## Windows

Install [Visual Studio 2022](https://docs.microsoft.com/en-us/visualstudio/releases/2022/release-notes), [CMake 3.15 or greater](https://cmake.org/download/) (prefer latest, 4.2.1 as of this writing), and [Git for windows](https://git-scm.com/download/win). Install **conan** (see section above), and optionally QtIFW (to build installers, see section below).  

Set the `PreferredToolArchitecture` environment variable to `x64` (this is the default anyways in MSVC 2019), this will use 64 bit compiler tools and performs much better (you may still create 32 bit builds with the 64 bit compiler tools).

Clone the OpenStudio repository, launch the CMake GUI, and select the source and build directories.  Configure build options and press generate.  Certain configuration options may require installation of additional dependencies, these are documented below.  After generating, open OpenStudio.sln in the build directory with Visual Studio and choose Build Solution.  

**Note: Long paths issues have arisen due to some dependencies of openstudio. We recommend cloning the repository to `C:\src\OpenStudioApplication` for example, and build in `C:\src\OpenStudioApplication\build\`**

Here are terminal instructions for cloning the repository, but you can achieve the same using your favorite Git GUI (Github for Windows, Atlassian Sourcetree, Gitkraken, to name a few)

```
cd C:\
mkdir src
cd src
git clone https://github.com/openstudiocoalition/OpenStudioApplication.git
cd OpenStudioApplication
conan install . --output-folder=./build --build=missing -c tools.cmake.cmaketoolchain:generator=Ninja -s compiler.cppstd=20 -s build_type=Release
cmake --preset conan-release

# Then you can tweak configure using CMake-GUI
```

Then configure using CMake-GUI

In CMake-GUI:
* "Where is the source code": `C:/src/OpenStudioApplication`
* "Where to build the binaries the source code": `C:/src/OpenStudioApplication/build`

![Specify build source](https://raw.githubusercontent.com/openstudiocoalition/OpenStudioApplication/develop/developer/doc/Wiki/CMake-Gui-specify_build_source.png)


* Hit configure. This takes a while as it will download dependencies (conan + others such as 

![CMake Configure step](https://raw.githubusercontent.com/openstudiocoalition/OpenStudioApplication/develop/developer/doc/Wiki/CMake-Gui-Configure.png)

**If you haven't set QT_INSTALL_DIR before the first configure, an error will be noted**. Locate the `QT_INSTALL_DIR` variable in the list **after ticking the "Advanced" box next to the search bar**, and fill it up with the path to where you have installed Qt. For eg, on Windows with `aqtinstall` instructions given above, it would be `C:\src\OpenStudioApplication\build\Qt-install\6.6.1\msvc2019_64`. **Then hit configure again**.

![CMake QT_INSTALL_DIR](https://raw.githubusercontent.com/openstudiocoalition/OpenStudioApplication/develop/developer/doc/Wiki/Cmake-QT_INSTALL_DIR.png)

Tweaks options as needed, hit configure until you can click "Generate". When Generating is done, you can open the solution placed in `./build` in Microsoft Visual Studio 2022.

## Linux

Ubuntu 24.04 is the primary version of Linux supported.  To install build dependencies:


```shell
sudo apt update
sudo apt install build-essential git cmake-curses-gui cmake-gui libssl-dev libxt-dev \
    libncurses5-dev libgl1-mesa-dev autoconf libexpat1-dev libpng-dev libfreetype6-dev \
    libdbus-glib-1-dev libglib2.0-dev libfontconfig1-dev libxi-dev libxrender-dev \
    libgeographic-dev libicu-dev chrpath bison libffi-dev libgdbm-dev libqdbm-dev \
    libreadline-dev libyaml-dev libharfbuzz-dev libgmp-dev patchelf python3-pip \
    mesa-common-dev patchelf ninja-build libxkbcommon-x11-dev 
```
 
----

Install CMake.

**Note**: there is now an up-to-date PPA from kitware! Refer to the instructions on https://apt.kitware.com/. Prefer this method!

Old way: manual build:

```shell
CMAKE_VERSION=4.2.1 # Update with latest by checking https://cmake.org/download/
wget https://github.com/Kitware/CMake/releases/download/v$CMAKE_VERSION/cmake-$CMAKE_VERSION.tar.gz
tar xfz cmake-$CMAKE_VERSION.tar.gz
cd cmake-$CMAKE_VERSION
./configure
make -j$(nproc)
sudo make install
```
  
## Mac

Install Xcode Command Line Tools and [CMake](https://cmake.org/download/).

Clone the OpenStudio repository, launch the CMake GUI, and select the source and build directories.  Configure build options and press generate.  Certain configuration options may require installation of additional dependencies, these are documented below. After generating, change directories into the build directory and run `make -j$(nproc)`.

## Clone, configure, and build

Clone the OpenStudio repository, create a build directory, and run ccmake:

```shell
git clone https://github.com/NREL/OpenStudioApplication.git
cd OpenStudioApplication
conan install . --output-folder=../OSApp-build-release --build=missing -c tools.cmake.cmaketoolchain:generator=Ninja -s compiler.cppstd=20 -s build_type=Release
cmake --preset conan-release \
  -DQT_INSTALL_DIR:PATH=/opt/Qt/6.5.2/gcc_64 \
  -DBUILD_PACKAGE:BOOL=ON
```


Configure build options and generate.  Certain configuration options may require installation of additional dependencies, these are documented below.  After generating, change directories into the build directory and run `make`.  

## Building Installer Packages

You should install QtIFW, via the Qt Online Installer or going to the https://download.qt.io/official_releases/qt-installer-framework/ page, or via aqtinstall.