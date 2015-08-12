# Building and installing on Mac

Please note, that compiling Linuxtrack for Mac is usually not necessary - you can grab the .dmg archive in the Downloads section - it should work on both PowerPC and Intel Macs in MacOS X 10.4 to 10.7...

#### Also note that due to supporting Tiger and PowerPC, development platform of choice is MacOS X 10.5. However, the compilation should work on 10.6 too(although I'm not using that, so I can't guarantee that)...

First of all, there are some prerequisites to download...

    libusb-1.0.8.tar.bz2 - [http://sourceforge.net/projects/libusb/files/libusb-1.0/](http://sourceforge.net/projects/libusb/files/libusb-1.0/)
    XPlane SDK 2.0.1 - [http://www.xsquawkbox.net/xpsdk/](http://www.xsquawkbox.net/xpsdk/)
    Qt SDK for Mac (Qt Libraries should do too) - [http://qt.nokia.com/downloads ](http://qt.nokia.com/downloads )

Install the Qt, now create a build directory somewhere and copy libusb-1.0.8.tar.bz2, bulk_config_data.tar.gz and unpacked SDK there too.

Finally open terminal, go to the build directory and check out the linuxtrack itself using command:

`git clone git@github.com:uglyDwarf/linuxtrack.git`  
Now the structure should look like this:

`...`
   `build`  
      `michal                  - checked out from svn`  
      `libusb-1.0.8.tar.bz2    - you can download it from sourceforge`  
      `bulk_config_data.tar.gz - trackIR firmware`  
      `SDK    `                 - unpacked XPlane SDK  


Go to the michal directory and run:

`./mac_build`

This should compile linuxtrack and create .dmg containing all that is needed. 