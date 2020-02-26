> [Wiki](Home) ▸ **Configuring OpenStudio Application Build Environments**

## Contents
Building OpenStudio Application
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

#### Windows

Install [Visual Studio 2017](https://docs.microsoft.com/en-us/visualstudio/releasenotes/vs2017-relnotes) Professional or Community (free for open source development) - or better yet install [Visual Studio 2019](https://docs.microsoft.com/en-us/visualstudio/releases/2019/release-notes) but make sure to install also 2017 build tools -, [CMake 3.15 or greater](https://cmake.org/download/), and [msysGit](http://msysgit.github.io/).  


*NEEDS UPDATE:*
Set the `PreferredToolArchitecture` environment variable to `x64`, this will use 64 bit compiler tools and performs much better (you may still create 32 bit builds with the 64 bit compiler tools). _Note: Visual Studio 2013 Express does not have the 64-bit compiler tools and will not work._

Clone the OpenStudio repository, launch the CMake GUI, and select the source and build directories.  Configure build options and press generate.  Certain configuration options may require installation of additional dependencies, these are documented below.  After generating, open OpenStudio.sln in the build directory with Visual Studio and choose Build Solution.  

#### Linux

Ubuntu Bionic 18.04 is the primary version of Linux supported.  To install build dependencies:


```shell
sudo apt install build-essential git cmake-curses-gui cmake-gui libssl-dev libxt-dev \
    libncurses5-dev libgl1-mesa-dev autoconf libexpat1-dev libpng-dev libfreetype6-dev \
    libdbus-glib-1-dev libglib2.0-dev libfontconfig1-dev libxi-dev libxrender-dev \
    libgeographic-dev libicu-dev chrpath bison libffi-dev libgdbm-dev libqdbm-dev \
    libreadline-dev libyaml-dev libharfbuzz-dev libgmp-dev patchelf python-pip
```
 
----

Install CMake

```shell
CMAKE_VERSION=3.15.0 # Update with latest by checking https://cmake.org/download/
wget https://github.com/Kitware/CMake/releases/download/v$CMAKE_VERSION/cmake-$CMAKE_VERSION.tar.gz
tar xfz cmake-$CMAKE_VERSION.tar.gz
cd cmake-$CMAKE_VERSION
./configure
make -j$(nproc)
sudo make install
```
  
#### Mac
Install Xcode and [CMake](https://cmake.org/download/).

Clone the OpenStudio repository, launch the CMake GUI, and select the source and build directories.  Configure build options and press generate.  Certain configuration options may require installation of additional dependencies, these are documented below. After generating, change directories into the build directory and run `make -j$(nproc)`.

## Clone, configure, and build

Clone the OpenStudio repository, create a build directory, and run ccmake:

```shell
git clone git@github.com:NREL/OpenStudio.git
cd OpenStudio
mkdir build
cd build
ccmake ..
```

Configure build options and generate.  Certain configuration options may require installation of additional dependencies, these are documented below.  After generating, change directories into the build directory and run `make`.  

### Building Installer Packages

#### Windows
Install [QtIFW](https://download.qt.io/official_releases/qt-installer-framework/3.1.1/QtInstallerFramework-win-x86.exe)

#### Linux
Install [QtIFW](https://download.qt.io/official_releases/qt-installer-framework/3.1.1/QtInstallerFramework-linux-x64.run)

#### Mac
Install [QtIFW](https://download.qt.io/official_releases/qt-installer-framework/3.1.1/QtInstallerFramework-mac-x64.dmg)

---

<h1>OpenStudio Dependencies</h1>

Most developers do not have to worry about building OpenStudio dependencies, the correct dependencies will be downloaded as needed when building the OpenStudio Application project.  Only developers needing to update the version of OpenStudio dependencies or provide dependency builds for new platforms need to read this section.  After new OpenStudio dependencies are built, they are uploaded to Amazon S3 and the `./CMakeLists.txt` file is updated to reference the new packages.

*Note that you will want to select `./meta` as the source directory.  Suggested build directory names are `build` or `super-build`, these names are ignored by git.*

### Build Qt
Download pre-built [Qt libraries](https://download.qt.io/official_releases/qt/) or source code *same link*.  More information on building your own QT libraries. https://doc.qt.io/qt-5/build-sources.html 

#### Ubuntu 18.04
    sudo apt install libfontconfig1-dev libfreetype6-dev libx11-dev libxext-dev libxfixes-dev libxi-dev libxrender-dev libxcb1-dev libx11-xcb-dev libxcb-glx0-dev libicu-dev libdrm-dev libxcomposite-dev libxcursor-dev libxi-dev libxrandr-dev libxtst-dev libdbus-1-dev libfontconfig-dev libpro libnss3-dev libatspi2.0-dev python bison flex gperf ninja-build