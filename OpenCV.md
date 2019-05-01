# Building OpenCV for compatibly with CoreCVS

  Please don't use openCV if you don't need it. Please use OpenCV if you feel you need it.

## Instructions

Before we begin choose preferred install path. I recommend /opt/opencv-3.4.6.
You would need ~4.6G of space.

```bash
mkdir -p ~/3rd_party/opencv
cd ~/3rd_party/opencv
wget https://codeload.github.com/opencv/opencv/zip/3.4.6 -O opencv-3.4.6.zip
unzip opencv-3.4.6.zip 
cd opencv-3.4.6/
mkdir build
cd build
# You probably want to switch off some modules to save space
# OpenCV PNG could probably interfere with Qt PNG support. Depends on the versions
cmake -DWITH_PNG=false -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/opt/opencv-3.4.6 ..

# Use all your cores
make -j 8 

# You can use checkinstall. Or we can just install it
sudo make install
```

Done. Your data is set. You need to refer it during build and run.

Before build make sure with_opencv in cvs-open.pri
```bash
export OPENCV_PATH=/opt/opencv-3.4.6
qmake -r
make -j 6
```
You should see 
```
Project MESSAGE: Compiling with OpenCV from /opt/opencv-3.4.6
Project MESSAGE: Using OpenCV 3.x
```
