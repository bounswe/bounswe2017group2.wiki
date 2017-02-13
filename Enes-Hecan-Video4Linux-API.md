#Video4Linux API
##Definition
An API makes things easier for the developers who want to write an application or graphical user interface or an algorithm etc. In that manner, Video4Linux API helps developers in order for getting their applications which are related to video operations running on Linux platforms. For example, if you want to see the video on your Linux computer which you are shooting with your digital camera, Video4Linux has essential interface functions to make your work easier.

##Specifications
This API is started to being developed in 1998 by Bill Dirks. It has upgraded many times and still going under some improvements. API has several interfaces, most fundamental ones are,

* Video Capture Interface takes the stream from a capture device such as a camera,
* Video Output Interface gives video stream to any peripheral such as screen, camera etc.,
* Video Overlay Interface simultaneously directs stream to display which is coming from camera. While doing that stream does not pass through the CPU,
* VBI Interfaces gives you the opportunity to access data while transferring,
* Radio Interface allows developers to access radio stream from AM and FM tuners.

Other than the interfaces, transformation styles of streams and supporting wide variety of stream types are not implemented very well during the development process. I think Windows has a better background in Video API evolution and more efficient interfaces compared to Linux APIs like Video4Linux.

##References
* [https://lwn.net/Articles/203924/](https://lwn.net/Articles/203924/)
* [https://linuxtv.org/wiki/index.php/Development:_Video4Linux_APIs](https://linuxtv.org/wiki/index.php/Development:_Video4Linux_APIs)