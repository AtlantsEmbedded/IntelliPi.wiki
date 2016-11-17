
<p>XML files are used to define software configuration on run-time. The benefit of using these files is that processes behavior can be changed without requiring to be rebuilt. While XML files provide alot of flexibility, <strong>the xmls themselves are not stable</strong>, yet, as many features remain to be incorporated or will be changed. Nevertheless, we decided to write down a reference guide to understand what the various fields are used for and list the range of values.</p>

<p>Keep in mind, that the xmls will be revised on a periodic basis as new features get implemented.</p>

<h2>Data interface configuration</h2>

<ul>
<li>
<p>
Field: <strong>&lt;debug&gt;</strong><br>
Descr: not used, reserved for code debugging<br>
Possible values:<br>
TRUE, enables debugging mode<br>
FALSE, disables debugging mode<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;device&gt;</strong><br>
Descr: defines the hardware that is connected to this interface <br>
Possible values:<br>
MUSE, Interaxon Muse headband<br>
FAKE_MUSE, a stub for the Interaxon Muse that generates fake data<br>
OPENBCI, the OpenBCI system, will be supported soon<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;keep_alive&gt;</strong><br>
Descr: indicate whether a "keep_alive" message needs to be posted to keep the device alive. (Will be removed eventually and automated device with device selection)<br>
Possible values:<br>
TRUE, a "keep_alive" is required<br>
FALSE, a "keep_alive" is not required<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;nb_data_channels&gt;</strong><br>
Descr: Number of data channels on the acquisition system, will be updated soon.<br>
Possible values:<br>
4, if using the Muse<br>
8, if using the OpenBCI<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;remote_addr&gt;</strong><br>
Descr: contains the bluetooth MAC address of the device to be paired<br>
Format:<br>
XX:XX:XX:XX:XX:XX, bluetooth MAC address, discover with hcitool scan utils<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;output_format&gt;</strong><br>
Descr: Defines how the data will be outputed from the data_interface<br>
Possible values:<br>
CSV, Column Separated Values, data dumped in a text file<br>
SHM, shared memory output, buffer to other processes<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;shm_key&gt;</strong><br>
Descr: active if SHM selected. The key to link with shared memory<br>
Format:<br>
XXXX, 4 digits integer, unique on the system<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;sem_key&gt;</strong><br>
Descr: active if SHM selected. The key to link with semaphore array<br>
Format:<br>
XXXX, 4 digits integer, unique on the system<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;window_size&gt;</strong><br>
Descr: Length of the buffer, this amount of sample is taken in, before the reader is notified. Implements the window of acquisition functionnality. This feature hasn't been tested extensively, values given as guidelines
Possible values:<br>
55-250 (Muse, 110 recommended)<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;nb_pages&gt;</strong><br>
Descr: Depth of the buffer, this will be update eventually to accomodate for overlapping windows.<br>
Possible values:<br>
2<br>
</p>
</li>
</ul>

<h2>Data preprocessing configuration</h2>

<ul>
<li>
<p>
Field: <strong>&lt;debug&gt;</strong><br>
Descr: not used, reserved for code debugging<br>
Possible values:<br>
TRUE, enables debugging mode<br>
FALSE, disables debugging mode<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;data_source&gt;</strong><br>
Descr: Defines where the data comes from.<br>
Possible values:<br>
SHM, Shared memory buffer, dumped by another process<br>
FAKE_DATA, use an internal fake data generator to stub data source<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;rd_shm_key&gt;</strong><br>
Descr: active if SHM selected. The key to link with shared memory of the input data buffer<br>
Format:<br>
XXXX, 4 digits integer, unique on the system<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;nb_channels&gt;</strong><br>
Descr: Number of channels in the data stream<br>
Possible values:<br>
1-128 (Muse: 4 recommended)<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;window_width&gt;</strong><br>
Descr: Width of the acquisition window.<br>
Possible values:<br>
55-250 (Muse: 110 recommended)<br>
</p>
</li>
<li>
<p>
Content of the feature vector, each field is TRUE or FALSE, whether it needs to be included in the feature buffer:<br>
<strong>&lt;timeseries&gt;</strong>, TRUE to include the raw data<br>
<strong>&lt;fft&gt;</strong>, TRUE to compute and include the fast fourier transform terms <br>
<strong>&lt;power_alpha&gt;</strong>, TRUE to compute and include the absolute power in the alpha band <br>
<strong>&lt;power_beta&gt;</strong>, TRUE to compute and include the absolute power in the beta band <br>
<strong>&lt;power_gamma&gt;</strong>, TRUE to compute and include the absolute power in the gamma band <br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;feature_dest&gt;</strong><br>
Descr: Defines where the features will be outputed from the data_preprocessing<br>
Possible values:<br>
CSV, Column Separated Values, features dumped in a text file<br>
SHM, shared memory output, buffer to other processes<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;wr_shm_key&gt;</strong><br>
Descr: active if SHM selected. The key to link with shared memory of the output feature buffer<br>
Format:<br>
XXXX, 4 digits integer, unique on the system<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;sem_key&gt;</strong><br>
Descr: active if SHM selected. The key to link with semaphore array<br>
Format:<br>
XXXX, 4 digits integer, unique on the system<br>
</p>
</li>
</ul>

<h2>Braintone</h2>
The xml of the braintone is provided as a reference, but each application can define its own fields.

<ul>
<li>
<p>
Field: <strong>&lt;debug&gt;</strong><br>
Descr: not used, reserved for code debugging<br>
Possible values:<br>
TRUE, enables debugging mode<br>
FALSE, disables debugging mode<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;feature_source&gt;</strong><br>
Descr: Defines where the features comes from.<br>
Possible values:<br>
SHM, Shared memory buffer, dumped by another process<br>
FAKE, use an internal fake feature generator to stub feature source<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;nb_channels&gt;</strong><br>
Descr: Number of channels in the features stream<br>
Possible values:<br>
1-128 (Muse: 4 recommended)<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;window_width&gt;</strong><br>
Descr: Width of the acquisition window.<br>
Possible values:<br>
55-250 (Muse: 110 recommended)<br>
</p>
</li>
<li>
<p>
Content of the feature vector, each field is TRUE or FALSE, whether it needs to be included in the feature buffer:<br>
<strong>&lt;timeseries&gt;</strong>, TRUE to include the raw data<br>
<strong>&lt;fft&gt;</strong>, TRUE to compute and include the fast fourier transform terms <br>
<strong>&lt;power_alpha&gt;</strong>, TRUE to compute and include the absolute power in the alpha band <br>
<strong>&lt;power_beta&gt;</strong>, TRUE to compute and include the absolute power in the beta band <br>
<strong>&lt;power_gamma&gt;</strong>, TRUE to compute and include the absolute power in the gamma band <br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;buffer_depth&gt;</strong><br>
Descr: Depth of the feature buffer.<br>
Possible values:<br>
2<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;eeg_harware_present&gt;</strong><br>
Descr: Indicates whether the application needs to wait for the hardware to be present.<br>
Possible values:<br>
TRUE, the application waits on the hardware before starting<br>
FALSE, the application starts without the hardware<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;training_set_size&gt;</strong><br>
Descr: Number of data points to be included in the training set<br>
Possible values:<br>
10-40 (20 recommended)<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;test_duration&gt;</strong><br>
Descr: Duration of the test phase in seconds, the program quits after<br>
Possible values:<br>
60-360 (or more)<br>
</p>
</li>
<li>
<p>
Field: <strong>&lt;avg_kernel&gt;</strong><br>
Descr: Width of the averaging kernel, the longer, the more more stable, but the less reactive as well<br>
Possible values:<br>
1-20 (5-10 recommended)<br>
</p>
</li>
</ul>