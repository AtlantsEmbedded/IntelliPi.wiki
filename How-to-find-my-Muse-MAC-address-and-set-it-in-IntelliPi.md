To find your Muse MAC address, you need to **have bluez installed** - If you installed the required packages listed [the Complete Guide to Get Started](https://github.com/AtlantsEmbedded/IntelliPi/wiki/Complete-guide-to-getting-started-with-the-Intellipi), you are good to go - and **have a Bluetooth device** (embedded or USB dongle). 

- **Set the Muse in Pairing mode**. For this press the button and hold it for 5 seconds, until the white LEDs begin flashing.

- Open a console and **type the following command**:
>hcitool scan

This command will list all Bluetooth devices within reach:
![](http://atlantsembedded.com/sites/default/files/wiki_hciscan.png)


**The Muse is identified by its name**. The number appended to it can also be used to tell Muses apart, as **the same number is printed on the headset, inside the left ear branch**. The number on the left ear branch is related to the MAC address but not sufficient, as the 3rd pair of digits from the right can also differ between Muses.

**The MAC address then needs to be copied** in the data_interface [XML config file](https://github.com/AtlantsEmbedded/IntelliPi/wiki/XML-configuration-files-reference) - default name is data_config.xml - **next to the tag < remote_addr >**.