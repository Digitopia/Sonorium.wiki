1 — First, install in the given order the software needed for jit.openni.mxo (object that reads Kinect's data from MaxMSP):
 
    1.1) install **libusb-1.0.9** package

    1.2) install **OpenNI 1.5.4.0**

      1.2.1) uncompress OpenNI

      1.2.2) open the terminal

      1.2.3) navigate to the uncompressed OpenNI folder

      1.2.4) then type "sudo ./install.sh", press enter and authenticate to install

    1.3) install **PrimeSense NITE 1.5.2.21** just like you've installed OpenNI

    1.4) install **PrimeSense Sensor KinectMod v0.9.3 (based on 5.1.2.1)**
   
2 - Install MaxMSP 6.0.7 or higher. 

3 - Download SONORIUM at https://github.com/Digitopia/Sonorium by clickin the button "Download Zip", and move it to the "packages" folder inside MaxMSP

4 - Install all SONORIUM dependencies, by moving them to any path visible to MaxMSP
   
    4.1) install jit.openni v0.8.8
   
    4.2) install cv.jit v1.7.2

    4.3) install OpenInstruments (https://github.com/p1nh0/OpenInstruments)


**Notes**
 
1 - these instruction apply only to OSX systems! 

2 - for future changes you should follow Dale Purrough's jit.openni github page at https://github.com/diablodale/jit.openni/wiki or his homepage at http://hidale.com/jit-openni/ 

3 - from the OpenInstruments package you will only need two objects: "o.f2i" and "o.listcomparison".

4 - to download SONORIUM latest version just go to the master branch, otherwise look for other branches for stable releases  