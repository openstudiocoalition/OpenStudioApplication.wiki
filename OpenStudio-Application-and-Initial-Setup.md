## Cloning and Setup

```
$ git clone -b BRANCH_NAME https://github.com/NREL/OpenStudioApplication/
$ mkdir build
$ cd build
```
Note - [OpenStudio](https://github.com/NREL/OpenStudio) (core SDK) is a dependency for this project and the SDK version info is defined in the [FindOpenStudioSDK.cmake](https://github.com/NREL/OpenStudioApplication/blob/develop/FindOpenStudioSDK.cmake). It is currently defaulted to use OpenStudio v3.0.0 and CMake will download this dependency from the official OpenStudio S3 distribution channel. You can define a different version in the [FindOpenStudioSDK.cmake](https://github.com/NREL/OpenStudioApplication/blob/develop/FindOpenStudioSDK.cmake) or use a local OpenStudio SDK .tar.gz file in your build folder if you are developing and testing a specific SDK version. CMake will detect the presence of an SDK tar.gz and not attempt to download it.

Once the correct SDK is configured, you can run the cmake setup. 

` $ cmake ../`  
If that completed successfully you can now build OpenStudioApplication  
` $ make package `  
 or if on a multicore machine, you can use parallel via `-j` option to speed up the build  
` $ make package -j num_cores`