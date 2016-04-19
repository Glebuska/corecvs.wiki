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
sudo apt-get install qtcreator gcc g++ libtbb-dev libcv-dev libhighgui-dev graphviz valgrind libxtst-dev
</pre> 
* You will also need to either build Google Test, or switch off all tests 
* Configuration is stored in file cvs-config.pri. Please edit it according to how you want to build the project
* Enter the root directory of the code enter
<pre>qmake -r && make</pre>

## cvs-config.pri

This file allows you to switch on and off several features of the build
 #  with_sse     - allow compiler and our code to use SSE
 #  with_sse3    
 #  with_sse4    
 #  with_avx     - allow compiler and our code to use AVX
 #  with_avx2    
 #  with_tbb     - try use TBB (Intel thread building blocks)
 #  with_blas    
 #  with_native  - auto detect configuration

Dependency related. If there is a problem  with a build try switching off dependences
 # with_ueye
 # with_





