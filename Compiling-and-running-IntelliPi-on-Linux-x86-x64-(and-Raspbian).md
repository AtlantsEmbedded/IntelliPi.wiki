(This page is under construction)


IntelliPi is pretty cool because it brings EEG signal analysis to the Raspberry Pi, but for development and debugging purpose, building the whole thing, copying to an SD card and SSHing to the Pi is somewhat of a costly overhead. 

The good news is that the processes of IntelliPi can be compiled and run on almost any Linux platform, without any problems. You can then quickly develop and test your code as you would do with any Linux program, until you are ready to test in the field with the Raspberry Pi. Further, the same loop can be used to run the IntelliPi on Raspbian.

The only limitation touches the fact that the Raspeberry Pi has IOs that your desktop obviously doesn't have. To overcome this, the IO libraries need to be stubbed. It's easy, and this will be explained later.

### Dependencies (ezXML and glib2.0)

Just a quick check on the dependencies required by the Pi.

It might be that you don't have glib2.0 installed on your system. To get it simply do a: 

>sudo apt-get install libglib-2.0-dev

ezXML provides the XML parsing functionalities required by the IntelliPi. When running on the Pi, it is packaged in by the OpenWRT build root. On your linux system however, is it not present. Unfortunately, there is no apt-get install defined for that package, it thus need to be done manually.

- Download

ezXML can be found at a few places, but the root location is here: [http://ezxml.sourceforge.net/](http://ezxml.sourceforge.net/) Download ezxml-0.8.6.tar.gz

- Decompress

Decompress the tar ball, this can be done in the download folder.

- Compile

This file contains the source code and the makefile, simply build the library using make

- Copy/Move files

After compilation as finished you need to copy/move two files:
_libezxml.a_ is a static library, I recommend to put it in /usr/lib
_ezxml.h_ needs to be copied to /usr/include

**Note:** if you try to copy these files by drag and drop using file explorer, it is likely that you do not have the right of access to do it. To start a file explorer with admin rights, open console and type:

>$sudo nautilus 

### Download IntelliPi

For this tutorial, we'll build the BrainTone application.

The IntelliPi is made of 3 processes: data_interface, data_preprocessing and the application (BrainTone)

You need to clone each process from the repository.

>git clone https://github.com/AtlantsEmbedded/atlants-DATA_interface.git data_interface_git

>git clone https://github.com/AtlantsEmbedded/atlants-DATA_preprocessing.git preprocessing_git

>git clone https://github.com/AtlantsEmbedded/atlants-braintone_app.git braintone_app_git

Personnally, I like to differentiate between my git local repository and my working folder so I suggest making a copy of the git folders.

### Stubbing wiringPi

You will also need the stub files.  

>git clone https://github.com/AtlantsEmbedded/x86-x64-stub-files.git stub_git

From the stub files, you need to copy paste wiringPi.c in the src folder of your braintone_app and the wiringPi.h/softone.h to the include folder.

You then need to modify the braintone_app makefile to add the following lines:

>(...)
>
>	src/xml.c \
>
>	++src/wiringPi.c \
>
>	src/supported_feature_input/fake_feature_generator.c \
>
>(...)
>
>	src/xml.o \
>
>	++src/wiringPi.o \
>
>	src/supported_feature_input/fake_feature_generator.o \
>
>(...)
>
>	xml.o: src/xml.c 
>
>	$(CC) -c $(CFLAGS) $(INCPATH) -o xml.o src/xml.c
>
>	++wiringPi.o: src/wiringPi.c
>
>	++$(CC) -c $(CFLAGS) $(INCPATH) -o wiringPi.o src/wiringPi.c
>	
>	fake_feature_generator.o: src/supported_feature_input/fake_feature_generator.c 
>
>	$(CC) -c $(CFLAGS) $(INCPATH) -o fake_feature_generator.o src/supported_feature_input/fake_feature_generator.c
>
>(...)


### Build IntelliPi

You can then build each processes independently running make into their respective folder. Watch out data_interface and data_preprocessing have an extra folder level in data_daemon and preprocess_daemon, a spandrel that made its way into the project.

### Running IntelliPi

You now need to adjust the xml config files - most importantly the MAC address of your Muse - and plugin your bluetooth dongle if needed.

You will now need to run these three commands to start the three processes. I like to use 3 consoles to do it (see figure). Top-left is data_interface, bottom-center data_preprocessing and top-right is my application.

>./data_interface config/data_config.xml

>./data_preprocessing config/preprocess_config.xml

>./braintone config/braintone_app_config.xml

![](http://atlantsembedded.com/sites/default/files/intellipi_x64.png)

At this point, you should get a the message confirmation that the "hardware is found..." by the data interface and the application should inform you that the training has started.