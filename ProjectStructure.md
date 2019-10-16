# Project Structure

## Core
Main part of the library, it contains primitives that are related to computer vision, computer graphics a bit on computational math. For more details have a look at core sub directories.

Requirements:
  None
Optional Requirements:
1. TBB (libtbb-dev)
2. OpenBLAS/LAPAKE (libopenblas-dev, liblapake-dev)

## Test-Core
Unit tests for core that are managed by googletest library.

Requirements:
1. googletest (Check [Build](https://github.com/PimenovAlexander/corecvs/wiki/Build) page to get installation options)
2. **Core**
Optional Requirements:
  None

## Test-Core-Perf
Preformance tests for core that are managed by googletest library.

Requirements:
1. googletest (Check [Build](https://github.com/PimenovAlexander/corecvs/wiki/Build) page to get installation options)
2. **Core**
Optional Requirements:
  None

## Wrappers

This directory contains functions that are only relevant with corresponding libraries and provide converters and portability layers.

### OpenCV
This sub-project contains code to interface with classical OpenCV library. You can switch OpenCV requirement off by unsetting _with_opencv_ from config.pri
Requirements:
1. **Core**
2. OpenCV (instruction how to build one - https://github.com/PimenovAlexander/corecvs/wiki/OpenCV)
Optional Requirements:
  None

### LibJpeg

### LibPNG

## Utils