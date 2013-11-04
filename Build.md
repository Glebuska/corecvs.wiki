# Instruction how to build a project

## Linux 

* Clone the repository
* Check if you have prerequisites installed 
<pre> sudo apt-get install qtcreator gcc g++ libtbb-dev libcv-dev libhighgui-dev graphviz valgrind libxtst-dev</pre> 
* Configuration is stored in file config.pri. Please edit it according to how you want to build the project
* Enter the root directory of the code enter
<pre>qmake -r && make</pre>


## Building GCC 4.7.0, GCC 4.8.0 (and almost any other GCC) for Ubuntu Linux

* Download GCC 4.7.0 from ftp://ftp.gwdg.de/pub/misc/gcc/releases/gcc-4.7.0/gcc-4.7.0.tar.gz
<pre>
wget ftp://ftp.gwdg.de/pub/misc/gcc/releases/gcc-4.7.0/gcc-4.7.0.tar.gz
</pre>
* Untar the archive 
<pre>
tar -zxvf gcc-4.7.0.tar.gz
cd gcc-4.7.0/
</pre>
* Install prerequisites
<pre>
sudo apt-get install libmpc-dev libmpfr-dev libgmp-dev gcc-multilib 
</pre>
* Configure setting prefix 
** Decide on the install path ( /opt/gcc-4.7 or ${HOME}/gcc-4.7 )
** Decide on the flags to compile compiler -g3 -O0 or -g3 -O3
<pre>
./configure --prefix=${HOME}/gcc-4.7 --enable-languages=c,c++ --disable-multilib --program-suffix=-4.7 --disable-bootstrap CFLAGS='-g3 -O0'
make -j 7
</pre>
depending on the OS you may need to run it like this 
<pre>
LIBRARY_PATH=/usr/lib/x86_64-linux-gnu make
</pre>

* Install if in home - then can be done from user, in /opt - use sudo
<pre>
make install 
</pre>
* Put gcc bin in path and set GCC_POSTFIX to 4.7 
<pre>
export PATH=${PATH}:/home/alexander/gcc-4.7/bin/
export GCC_POSTFIX=4.7
</pre>
* To compile the project uncomment gcc_env_toolchain in config.pri
* Final list 
<pre>
wget ftp://ftp.gwdg.de/pub/misc/gcc/releases/gcc-4.7.2/gcc-4.7.2.tar.gz
tar -zxvf gcc-4.7.2.tar.gz
cd gcc-4.7.2/
sudo apt-get install libmpc-dev libmpfr-dev libgmp-dev gcc-multilib 
./configure --prefix=/opt/gcc-4.7 --enable-languages=c,c++ --disable-multilib --program-suffix=-4.7 --disable-bootstrap CFLAGS='-g3 -O2'
make -j 7
sudo make install 
sudo sh -c 'echo "export PATH=\"/opt/gcc-4.7/bin/\":\$PATH" >>/etc/profile.d/gcc4.7.sh'
sudo sh -c 'echo "/opt/gcc-4.7/lib" >>/etc/ld.so.conf.d/gcc-4.7.conf'
sudo sh -c 'echo "/opt/gcc-4.7/lib64" >>/etc/ld.so.conf.d/gcc-4.7.conf'
sudo ldconfig
</pre>

and 4.8.0
<pre>
wget ftp://ftp.gwdg.de/pub/misc/gcc/releases/gcc-4.8.0/gcc-4.8.0.tar.gz
tar -zxvf gcc-4.8.0.tar.gz
cd gcc-4.8.0/
sudo apt-get install libmpc-dev libmpfr-dev libgmp-dev gcc-multilib 
./configure --prefix=/opt/gcc-4.8 --enable-languages=c,c++ --disable-multilib --program-suffix=-4.8 --disable-bootstrap CFLAGS='-g3 -O2'
make -j 7
sudo make install 
sudo sh -c 'echo "export PATH=\"/opt/gcc-4.8/bin/\":\$PATH" >>/etc/profile.d/gcc4.8.sh'
sudo sh -c 'echo "/opt/gcc-4.8/lib" >>/etc/ld.so.conf.d/gcc-4.8.conf'
sudo sh -c 'echo "/opt/gcc-4.8/lib64" >>/etc/ld.so.conf.d/gcc-4.8.conf'
sudo ldconfig
</pre>