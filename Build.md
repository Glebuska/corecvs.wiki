# Instruction how to build a project

## Linux 
* Get git 
<pre>sudo apt-get install git</pre>
* Clone the repository 
<pre>
mkdir student
cd student
git clone https://github.com/PimenovAlexander/corecvs.git .
</pre>
* Check if you have prerequisites installed (Qt should be Qt5)
<pre> 
sudo apt-get install qt5-default qt5-qmake gcc g++ 
sudo apt-get install libqt5serialport5-dev
</pre> 
* Optional prerequisites. I recommend installing them, otherwise you will have to switch them off in cvs-config.pri file.
<pre> 
sudo apt-get install libtbb-dev libcv-dev libhighgui-dev graphviz valgrind libxtst-dev
sudo apt-get install libavcodec-dev libavutil-dev libavformat-dev libswscale-dev
</pre> 
* You will also need to either build Google Test (http://askubuntu.com/questions/145887/why-no-library-files-installed-for-google-test), or switch off all tests. Let's review your options

1. Install gest in the system (not ideal)
<pre> 
sudo apt-get install libgtest-dev cmake
cd /usr/src/gtest
sudo cmake .
sudo make
sudo mv libg* /usr/lib/
</pre> 

2. Clone gtest inside our repo (recommended)
So far it is not submodule for political reasons. You may do it submodule in your fork.
<pre> 
mkdir -P siblings
cd ./siblings
git clone https://github.com/google/googletest.git 
cp -r googletest/googletest gtest
</pre> 

Alternatively
<pre> 
cd ./siblings
./clone_gtest.sh
</pre> 

After this - cvs-open.pro would find it.

3. Disable tests on cvs-open.pro (discouraged)
* Configuration is stored in file cvs-config.pri. Please edit it according to how you want to build the project
* Enter the root directory of the code enter
<pre>qmake -r && make</pre>
Or on all cores
<pre>qmake -r && make -j</pre>

## Tips for building with QtCreator

NB. **Please switch shadow build off**

## cvs-config.pri

This file allows you to switch on and off several features of the build
 *  with_sse     - allow compiler and our code to use SSE
 *  with_sse3    
 *  with_sse4    
 *  with_avx     - allow compiler and our code to use AVX
 *  with_avx2    
 *  with_tbb     - try use TBB (Intel thread building blocks)
 *  with_blas    - try use BLAS (OpenBlas or MKL)
 *  with_native  - auto detect configuration

Dependency related. If there is a problem  with a build try switching off dependences
 * with_ueye     - add IDS UEye camera support
 * with_opencv   - add openCV wrappers
 * with_avcodec  - add AV Codec support for input (needs libavcodec-dev libavutil-dev)






