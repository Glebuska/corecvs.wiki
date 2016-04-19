# Instruction how to build a project

## Linux 

* Clone the repository
* Check if you have prerequisites installed 
<pre> sudo apt-get install qtcreator gcc g++ libtbb-dev libcv-dev libhighgui-dev graphviz valgrind libxtst-dev</pre> 
* Configuration is stored in file config.pri. Please edit it according to how you want to build the project
* Enter the root directory of the code enter
<pre>qmake -r && make</pre>


