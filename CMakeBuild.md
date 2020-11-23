# Instruction how to build a project

## CI

  Continuous integration is partially supported for this build using Github Actions. 
  Please check [Status](https://github.com/PimenovAlexander/corecvs/actions) for the build. If the build is ok, most probably problem is on your side. You can use [workflow scripts](https://github.com/PimenovAlexander/corecvs/tree/master_cmake/.github/workflows) as a reference 
  
  Build status for [master_cmake](https://github.com/PimenovAlexander/corecvs/tree/master_cmake) branch without OpenCV built with [ccpp.yaml](https://github.com/PimenovAlexander/corecvs/blob/master_cmake/.github/workflows/ccpp.yaml)

master_cmake - ![](https://github.com/PimenovAlexander/corecvs/workflows/CMake_Ubuntu/badge.svg?branch=master_cmake)

master_cmake - ![](https://github.com/PimenovAlexander/corecvs/workflows/CMake_Ubuntu_No_OpenCV/badge.svg?branch=master_cmake)

apimenov_http - ![](https://github.com/PimenovAlexander/corecvs/workflows/CMake_Ubuntu/badge.svg?branch=apimenov_http)


Build status for [opencv_build_instructions](https://github.com/PimenovAlexander/corecvs/blob/opencv_build_instructions/.github/workflows/ubuntu_opencv_from_scratch.yml) branch

![](https://github.com/PimenovAlexander/corecvs/workflows/Ubuntu_Build_OpenCV_FromScratch/badge.svg?branch=opencv_build_instructions)


## Linux 

A word on prerequisites. Core of the project has no dependances and should work with C++14. Only prerequisite would be cmake. However if you only need core, you would have to comment out all the other sub-projects. 

* Get git 
<pre>sudo apt-get install git</pre>

* Get cmake
<pre>sudo apt-get install cmake</pre>

* Clone the repository 

<pre>mkdir student
cd student
git clone https://github.com/PimenovAlexander/corecvs.git .</pre>

* Check if you have prerequisites installed (Qt should be Qt5)
<pre>sudo apt-get install qt5-default qt5-qmake gcc g++ 
sudo apt-get install libqt5serialport5-dev</pre> 

### Optional prerequisites. 

I recommend installing them, it they are available they would be used automatically.

<pre>sudo apt-get install libjpeg-dev libpng-dev libgif-dev</pre>
<pre>sudo apt-get install libopenblas-dev liblapacke-dev</pre>
<pre>sudo apt-get install libfftw3-dev libsoapysdr-dev libevent-dev</pre>
<pre>sudo apt-get install libtbb-dev</pre>

### Optional prerequisites II. 

I recommend installing them, otherwise you will have to switch them off using CMake GUI.

Ubuntu Xenial
<pre> 
sudo apt-get install libtbb-dev libcv-dev libhighgui-dev graphviz valgrind libxtst-dev
sudo apt-get install libavcodec-dev libavutil-dev libavformat-dev libswscale-dev
</pre> 

Ubuntu Cosmic 18.10
<pre> 
sudo apt-get install libtbb-dev libopencv-*3.* graphviz valgrind libxtst-dev
sudo apt-get install libavcodec-dev libavutil-dev libavformat-dev libswscale-dev
</pre> 


### QScript 

  If you get error with qscript module you can add following packages
  <pre> sudo apt-get install qtscript-tools qtscript5-dev </pre>

### GTest 

You will also need to build Google Test (http://askubuntu.com/questions/145887/why-no-library-files-installed-for-google-test), or switch off all tests. This step is done automatically with cmake.

### Actual Build

  In the root directory of the code please execute
<pre>
mkdir build
cd build
cmake ..
make
</pre>
Or on all cores
<pre>
mkdir build
cd build
cmake ..
make -j
</pre>

* Note that building with all cores may cause UI frees and performance degradations on some platforms, so you might want to use
<pre>
make -j{number of your cores - 1}
</pre>
as the last step

## Third-party libraries 

### OpenCV
   Currently we support OpenCV 3.X
   You could either build it yourself or install from repository - [OpenCV guide](https://github.com/PimenovAlexander/corecvs/wiki/OpenCV) 

## Manual build configuration

CMake allows you to configure your build. Type <pre>ccmake .</pre> in root directory to see the options; hit <pre>t</pre> to see advanced options.
 *  WITH_CUSTOM_CONFIGURATION  - manually specify the instruction set to be used in generated code. When OFF, configuration will be auto-detected
 *  with_sse                   - allow the compiler and our code to use SSE instructions. Only works when WITH_CUSTOM_CONFIGURATION is ON
 *  with_sse3                  - allow the compiler and our code to use SSE 3 instructions. Only works when WITH_CUSTOM_CONFIGURATION is ON
 *  with_sse4_1                - allow the compiler and our code to use SSE 4.1 instructions. Only works when WITH_CUSTOM_CONFIGURATION is ON
 *  with_sse4_2                - allow the compiler and our code to use SSE 4.2 instructions. Only works when WITH_CUSTOM_CONFIGURATION is ON
 *  with_avx                   - allow the compiler and our code to use AVX instructions. Only works when WITH_CUSTOM_CONFIGURATION is ON
 *  with_avx2                  - allow the compiler and our code to use AVX 2 instructions. Only works when WITH_CUSTOM_CONFIGURATION is ON
 *  USE_TBB                    - whether should use TBB (Intel thread building blocks)
 *  USE_OPENBLAS               - whether should use BLAS (OpenBlas or MKL)
 *  USE_OPENCV                 - whether should use OpenCV
 *  USE_AVCODEC                - whether should use Avcodec
 *  USE_LIBGPEG                - whether should use LibJpeg
 *  USE_LIBPNG                 - whether should use LibPng
 *  WITH_OPENGL                - whether should use OpenGL

## Cleanup

Cleaning might sometimes help to fix creepy errors. Options include:
 * **Caution.** Burn all non committed and not belonging to work copy to the ground.
   <pre>git clean -dfx</pre>
 * rm -rf build

## Mac
Similar steps might work. The configuration will be auto-detected

## Windows
Similar steps might work. The configuration will not be auto-detected, you may want to configure the processor architecture manually
