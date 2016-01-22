<h2>Requirements</h2>

<p>Prior to this tutorial, make sure you have:</p>
<ul>
<li>completed the Complete Guide to Getting Started.</li>
<li>a USB 2.0 Bluetooth dongle (specifically CSR)</li>
<li>a MUSE EEG</li>
<li>a Piezo buzzer and two wires <@diagram to come></li>
</ul>

<h2>IntelliPi configuration</h2>
<p>Make sure to select the following packages in the menuconfig (some are there by default, but better be sure):</p>
<ul>
<li>Atlants->Application-><strong>braintone_app</strong></li>
<li>Atlants->Interface-><strong>DATA_interface</strong></li>
<li>Atlants->preprocessing-><strong>DATA_preprocessing</strong></li>
<li>Atlants-GPL->librairies-><strong>wiringPi</strong></li>
<li>Librairies-><strong>bluez-libs</strong></li>
<li>Utilities-><strong>bluez-utils</strong></li>
</ul>

<p>You can now build the image and dd it to an SD card, by following the instructions in the Getting Started Section.</p>

<h2>Hardware configuration</h2>
<p>Before powering up the Raspberry Pi, make sure to attach the piezo-buzzer to GPIO 1 (wiringPI convention). The correct way to connect it is indicated in the following schematic:</p>



<h2>Application configuration</h2>
<p>You can now power up the Raspberry Pi and SSH to it, by following the instructions in the Getting Started.</p>
<p>You then need to find the MAC address of your Muse. To do this, power up the Muse and scan using the following command:</p> 
<blockquote>$hcitool scan</blockquote>

<p>Take note of the MAC address and copy it in the config file - using the vi text editor - of the DATA_interface located:</p>
<blockquote>/intelli/data/config/data_config.xml</blockquote>
<p>Copy within the <remote_addr> xml tags</p>

<p>Take note of the MAC address and copy it in the config file of the DATA_interface located:</p>
<blockquote>/intelli/data/config/data_config.xml</blockquote>
<h2>Launching the application</h2>