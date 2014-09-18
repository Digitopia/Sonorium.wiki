1 — First, **download** the software packages needed to run _jit.openni.maxpat_: [libusb-1.0.9](http://sourceforge.net/projects/libusb/files/libusb-1.0/libusb-1.0.9/libusb-1.0.9.tar.bz2/download), [OpenNI 1.5.4.0](http://s3.amazonaws.com/hidale/webcontent/openni/OpenNI-Bin-Dev-MacOSX-v1.5.4.0.tar.zip), [PrimeSense NITE 1.5.2.21](http://s3.amazonaws.com/hidale/webcontent/openni/NITE-Bin-MacOSX-v1.5.2.21.tar.zip) and [PrimeSense Sensor KinectMod v0.9.3 (based on 5.1.2.1)](http://s3.amazonaws.com/hidale/webcontent/openni/SensorKinect093-Bin-MacOSX-v5.1.2.1.tar.bz2_.zip). Then **install** them in the given order: 
 
    1.1) install **libusb-1.0.9** package

    1.2) install **OpenNI 1.5.4.0**

      1.2.1) uncompress OpenNI

      1.2.2) open the terminal

      1.2.3) navigate to the uncompressed OpenNI folder

      1.2.4) then type "sudo ./install.sh", press enter and authenticate to install

    1.3) install **PrimeSense NITE 1.5.2.21** just like you've installed OpenNI

    1.4) install **PrimeSense Sensor KinectMod v0.9.3 (based on 5.1.2.1)**
   
2 - Install MaxMSP 6.0.7 to 6.1.2 (all other versions might be incompatible). If you just want to install the compiled application skip the next steps and read "How to install.txt" to finish the installation.  

3 - [Download Sonorium](https://github.com/Digitopia/Sonorium/releases/), and move it to the "packages" folder inside MaxMSP

4 - Install all SONORIUM dependencies, by moving them to any path visible to MaxMSP
   
    4.1) install jit.openni v0.8.8
   
    4.2) install cv.jit v1.7.2

    4.3) install TA-Library (https://github.com/p1nh0/TA-Library)


**Notes**
 
1 - these instruction apply only to OSX systems! 

2 - for future changes you should follow Dale Purrough's jit.openni github page at https://github.com/diablodale/jit.openni/wiki or his homepage at http://hidale.com/jit-openni/ 

3 - from the TA-Library package you will only need three objects: "ta.f2i", "ta.listcomparison" and "ta.symbolchange".