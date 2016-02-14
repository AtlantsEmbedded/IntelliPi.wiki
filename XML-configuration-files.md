
<h2>XML configuration file reference</h2>

<p>XML files are used to define software configuration on run-time. The benefit of using these files is that processes behavior can be changed without requiring to be rebuilt. While the system is of great use, the xmls are not stable, yet, as many features remain to be incorporated. Nevertheless, we decided to write down a reference guide to understand what the various fields are used for and list the range of values.</p>

<p>Keep in mind, that the xmls will be revised on a periodic basis as new features get implemented.</p>

<h2>Data interface configuration</h2>

<ul>
<li>
Field:<strong>&lt;debug&gt;</strong><br>
Descr: not used, reserved for code debugging<br>
Possible values:<br>
TRUE, enables debugging mode<br>
FALSE, disables debugging mode<br>
</li>

<li>Field:<strong>&lt;device&gt;</strong><br>
Descr: defines the hardware that is connected to this interface <br>
Possible values:
MUSE, Interaxon Muse headband<br>
FAKE_MUSE, a stub for the Interaxon Muse that generates fake data<br>
OPENBCI, the OpenBCI system, will be supported soon<br>
</li>
<li>
Field:<strong>&lt;keep_alive&gt;</strong><br>
Descr: indicate whether a "keep_alive" message needs to be posted to keep the device alive. (Will be removed eventually and automated device with device selection)<br>
Possible values:<br>
TRUE, a "keep_alive" is required<br>
FALSE, a "keep_alive" is not required<br>
</li>
<li>
Field:<strong>&lt;nb_data_channels&gt;</strong><br>
Descr: Number of data channels on the acquisition system, will be updated soon.<br>
Possible values:<br>
4<br>
</li>
<li>
Field:<strong>&lt;remote_addr&gt;</strong><br>
Descr: contains the bluetooth MAC address of the device to be paired<br>
Format:<br>
XX:XX:XX:XX:XX:XX, bluetooth MAC address, discover with hcitool scan utils<br>
</li>
<li>
Field:<strong>&lt;output_format&gt;</strong><br>
Descr: Defines how the data will be outputed from the data_interface<br>
Possible values:<br>
CSV, Column Separated Values, data dumped in a text file<br>
SHM, shared memory output, buffer to other processes<br>
</li>
<li>
Field:<strong>&lt;shm_key&gt;</strong><br>
Descr: active if SHM selected. The key to link with shared memory<br>
Format:<br>
XXXX, 4 digits integer, unique on the system<br>
</li>
<li>
Field:<strong>&lt;sem_key&gt;</strong><br>
Descr: active if SHM selected. The key to link with semaphore array<br>
Format:<br>
XXXX, 4 digits integer, unique on the system<br>
</li>
<li>
Field:<strong>&lt;window_size&gt;</strong><br>
Descr: Length of the buffer, this amount of sample is taken in, before the reader is notified. Implements the window of acquisition functionnality. This feature hasn't been tested extensively, values given as guidelines
Possible values:<br>
55-250 (Muse, 110 recommended)<br>
</li>
<li>
Field:<strong>&lt;nb_pages&gt;</strong><br>
Descr: Depth of the buffer, this will be update eventually to accomodate for overlapping windows.<br>
Possible values:<br>
2<br>
</li>
</ul>

<h2>Data preprocessing configuration</h2>

<ul>
Field:&lt;debug&gt;
Descr: not used, reserved for code debugging
Possible values:
TRUE, enables debugging mode
FALSE, disables debugging mode

Field:&lt;data_source&gt;
Descr: Defines where the data comes from.
Possible values:
SHM, Shared memory buffer, dumped by another process
FAKE_DATA, use an internal fake data generator to stub data source

Field:&lt;rd_shm_key&gt;
Descr: active if SHM selected. The key to link with shared memory of the input data buffer
Format:
XXXX, 4 digits integer, unique on the system

Field:&lt;nb_channels&gt;
Descr: Number of channels in the data stream
Possible values:
1-128 (Muse: 4 recommended)

Field:&lt;window_width&gt;
Descr: Width of the acquisition window.
Possible values:
55-250 (Muse: 110 recommended)

Content of the feature vector, each field is TRUE or FALSE, whether it needs to be included in the feature buffer:
&lt;timeseries&gt;, TRUE to include the raw data
&lt;fft&gt;, TRUE to compute and include the fast fourier transform terms 
&lt;power_alpha&gt;, TRUE to compute and include the absolute power in the alpha band 
&lt;power_beta&gt;, TRUE to compute and include the absolute power in the beta band 
&lt;power_gamma&gt;, TRUE to compute and include the absolute power in the gamma band 

Field:&lt;feature_dest&gt;
Descr: Defines where the features will be outputed from the data_preprocessing
Possible values:
CSV, Column Separated Values, features dumped in a text file
SHM, shared memory output, buffer to other processes

Field:&lt;wr_shm_key&gt;
Descr: active if SHM selected. The key to link with shared memory of the output feature buffer
Format:
XXXX, 4 digits integer, unique on the system

Field:&lt;sem_key&gt;
Descr: active if SHM selected. The key to link with semaphore array
Format:
XXXX, 4 digits integer, unique on the system
</ul>

<h2>Braintone</h2>
The xml of the braintone is provided as a reference, but each application can define its own fields.

<ul>
Field:&lt;debug&gt;
Descr: not used, reserved for code debugging
Possible values:
TRUE, enables debugging mode
FALSE, disables debugging mode

Field:&lt;feature_source&gt;
Descr: Defines where the features comes from.
Possible values:
SHM, Shared memory buffer, dumped by another process
FAKE, use an internal fake feature generator to stub feature source

Field:&lt;nb_channels&gt;
Descr: Number of channels in the features stream
Possible values:
1-128 (Muse: 4 recommended)

Field:&lt;window_width&gt;
Descr: Width of the acquisition window.
Possible values:
55-250 (Muse: 110 recommended)

Content of the feature vector, each field is TRUE or FALSE, whether it needs to be included in the feature buffer:
&lt;timeseries&gt;, TRUE to include the raw data
&lt;fft&gt;, TRUE to compute and include the fast fourier transform terms 
&lt;power_alpha&gt;, TRUE to compute and include the absolute power in the alpha band 
&lt;power_beta&gt;, TRUE to compute and include the absolute power in the beta band 
&lt;power_gamma&gt;, TRUE to compute and include the absolute power in the gamma band 

Field:&lt;buffer_depth&gt;
Descr: Depth of the feature buffer.
Possible values:
2

Field:&lt;eeg_harware_present&gt;
Descr: Indicates whether the application needs to wait for the hardware to be present.
Possible values:
TRUE, the application waits on the hardware before starting
FALSE, the application starts without the hardware

Field:&lt;training_set_size&gt;
Descr: Number of data points to be included in the training set
Possible values:
10-40 (20 recommended)

Field:&lt;test_duration&gt;
Descr: Duration of the test phase in seconds, the program quits after
Possible values:
60-360 (or more)

Field:&lt;avg_kernel&gt;
Descr: Width of the averaging kernel, the longer, the more more stable, but the less reactive as well
Possible values:
1-20 (5-10 recommended)
</ul>