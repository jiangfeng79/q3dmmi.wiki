Welcome to the q3dmmi wiki!

##  What is it?
This is a simple C++ application which reads Shape file format vector 2D graphics data and renders in an Opengl context. 60FPS refresh rate of vector graphics is easily achieved with moderate PC hardware.

[[https://github.com/jiangfeng79/q3dmmi/blob/master/hmiios2014/Screenshots/1.png|alt=screenshot1]]
[[https://github.com/jiangfeng79/q3dmmi/blob/master/hmiios2014/Screenshots/2.png|alt=screenshot2]]
[[https://github.com/jiangfeng79/q3dmmi/blob/master/hmiios2014/Screenshots/3.png|alt=screenshot3]]
[[https://github.com/jiangfeng79/q3dmmi/blob/master/hmiios2014/Screenshots/4.png|alt=screenshot4]]
[[https://github.com/jiangfeng79/q3dmmi/blob/master/hmiios2014/Screenshots/5.png|alt=screenshot5]]
[[https://github.com/jiangfeng79/q3dmmi/blob/master/hmiios2014/Screenshots/6.png|alt=screenshot6]]

## How to build it
[AppVeyor](https://ci.appveyor.com/project/jiangfeng79/q3dmmi) is supported

Manual build:
* Dev tools:
Visual studio 2013+ with qt addin plugin; QT 5.x
* Dev libs:
[Shapelib](http://shapelib.maptools.org/)
`nmake /f makefile.vc`
or `./configure;make;make install`
* Map data(OSM):
[Mapzen](https://mapzen.com/data/metro-extracts/), For demonstration purpose, Singapore map is included.

## About shapelib
You are advised to read shapelib documents before building q3dmmi.
The shapelib should be built by the same compiler; by default lib is read from the parallel directory of which q3dmmi is located, you can find more information from visual studio project settings.

## Other Gis libraries
The shape file is the simplest data format I can find for demonstration purpose.
For more interesting data format support, e.g. S57 seachart, you can find [GDAL](http://www.gdal.org/) as a good source of information to explore.