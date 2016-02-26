IntelliPi is pretty cool because it can run on the Raspberry Pi, but for development and debugging purpose, building the whole thing is somewhat of a costly overhead. The good news is that the processes of IntelliPi can be compiled and run on your Linux platform, without any problems. You can then quickly develop and test your code as you would do with any Linux program, until you are ready to test in the field with the Raspberry Pi.

I addition, this side way allow for anyone to use the IntelliPi as a desktop application and even to compile and run the IntelliPi on a Raspbian system.

# Installing ezXML
ezXML provides the XML parsing functionalities required by the IntelliPi. When running on the Pi it is packaged in by the OpenWRT build root. On your linux system however, is it not present. Unfortunately, there is no apt-get install defined for that package, it thus need to be done manually.

## 1) Download
ezXML can be found at a few places, but the root location is here: [http://ezxml.sourceforge.net/](http://ezxml.sourceforge.net/) Download ezxml-0.8.6.tar.gz
- Decompress
Decompress
- Compile
- Copy/Move files
* the file called libezxml.a is a static library, I recommend to put it in /usr/lib
* the header file ezxml.h needs to be copied to /usr/include

Note: if you try to copy these files by drag and drop using file explorer, it is likely that you do not have the right of access to do it. To start a file explorer with admin rights, open console and type

$sudo nautilus 