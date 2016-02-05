# Add a new device to the upnpx stack

upnpx has built in support for a number of devices and services, but it is possible you just need another one because new specifications are released or the device was not added from the start.

  * _Check the [Device Factory](http://code.google.com/p/upnpx/source/browse/trunk/src/upnp/DeviceFactory.m) to get the latest list of built-in Devices, for Services check the source tree._

Although it is possible to work with unknown devices and service through the Base classes [BasicUPnPDevice.h](http://code.google.com/p/upnpx/source/browse/trunk/src/api/BasicUPnPDevice.h) and [BasicUPnPService.h](http://code.google.com/p/upnpx/source/browse/trunk/src/api/BasicUPnPService.h) it is adviced to add full support for your new device to the stack. This will save you work in the long run.

Part of the source tree is the project [scpdcodegenerator](http://code.google.com/p/upnpx/source/browse/#svn%2Ftrunk%2Fprojects%2Fscpdcodegenerator%2Fscpdcodegenerator.xcodeproj) which is a command line tool made to generate the service Soap Action classes from the XML descriptions.

The following section explains the steps to add a new device.


**Example, add the "DigitalSecurityCamera" device:**
<br>

1. Check the specifications and find the Services used by the Device:<br>
<a href='http://www.upnp.org/specs/ha/UPnP-ha-DigitalSecurityCamera-v1-Device.pdf'>http://www.upnp.org/specs/ha/UPnP-ha-DigitalSecurityCamera-v1-Device.pdf</a>

From the specifications we learn that the DigitalSecurityCamera:1 has the following services:<br>
<ul><li><a href='http://www.upnp.org/specs/ha/UPnP-ha-StillImage-v1-Service.pdf'>http://www.upnp.org/specs/ha/UPnP-ha-StillImage-v1-Service.pdf</a>
</li><li><a href='http://upnp.org/specs/ha/UPnP-ha-Settings-v1-Service.pdf'>http://upnp.org/specs/ha/UPnP-ha-Settings-v1-Service.pdf</a>
</li><li><a href='http://www.upnp.org/specs/ha/UPnP-ha-MotionImage-v1-Service.pdf'>http://www.upnp.org/specs/ha/UPnP-ha-MotionImage-v1-Service.pdf</a></li></ul>

<br>

2. For all Services; get the Service descriptions in section <b>3.  XML Service Description</b> and save them in XML files. Often the XML files are released as well so that saves the copy.<br>
<br>
For this example we now have the following XML files with service descriptions:<br>
<ul><li>DigitalSecurityCameraStillImage1.xml<br>
</li><li>DigitalSecurityCameraSettings1.xml<br>
</li><li>DigitalSecurityCameraMotionImage1.xml</li></ul>

<br>

3. Use <a href='http://code.google.com/p/upnpx/source/browse/#svn%2Ftrunk%2Fprojects%2Fscpdcodegenerator%2Fscpdcodegenerator.xcodeproj'>scpdcodegenerator</a> to create the Service Classes with the Soap Actions:<br>
<br>
<pre><code>./scpdcodegenerator DigitalSecurityCameraStillImage1.xml DigitalSecurityCameraStillImage1<br>
./scpdcodegenerator DigitalSecurityCameraSettings1.xml DigitalSecurityCameraSettings1<br>
./scpdcodegenerator DigitalSecurityCameraMotionImage1.xml DigitalSecurityCameraMotionImage1 <br>
<br>
<br>
iMac:upnpx bruno$ ls -al *.m *.h<br>
-rw-r--r--@ 1 bruno  staff   2189 May 26 23:37 SoapActionsDigitalSecurityCameraMotionImage1.h<br>
-rw-r--r--@ 1 bruno  staff  11774 May 26 23:37 SoapActionsDigitalSecurityCameraMotionImage1.m<br>
-rw-r--r--@ 1 bruno  staff   1334 May 26 23:33 SoapActionsDigitalSecurityCameraSettings1.h<br>
-rw-r--r--@ 1 bruno  staff   7784 May 26 23:33 SoapActionsDigitalSecurityCameraSettings1.m<br>
-rw-r--r--@ 1 bruno  staff   1682 May 26 23:31 SoapActionsDigitalSecurityCameraStillImage1.h<br>
-rw-r--r--@ 1 bruno  staff   9060 May 26 23:31 SoapActionsDigitalSecurityCameraStillImage1.m<br>
iMac:upnpx bruno$ <br>
</code></pre>

<b>Check if the tool does not report an error, if this happens check and correct the XML file.</b>

<br>

4. Put the Generated files in the upnpx project:<br>
<ul><li>Copy the header-files to the API:<br>
<ul><li>./upnpx/src/api/<br>
</li></ul></li><li>Copy the definition files (.m) to the upnp folder:<br>
<ul><li>./upnpx/src/upnp/<br>
</li></ul></li><li>Add the files to the upnpx project.</li></ul>

<br>

5. Create the following files:<br>
<ul><li>./upnpx/src/api/DigitalSecurityCamera1Device.h<br>
</li><li>./upnpx/src/upnp/DigitalSecurityCamera1Device.m</li></ul>

And add them to the upnpx project.<br>
<br>
Write the code for those 2 files. The most convenient way is to copy/paste the code of MediaServer1Device and change the services with the ones that belong to your new device (the ones you just created)<br>
<br>
Example:<br>
<ul><li><a href='http://code.google.com/p/upnpx/source/browse/trunk/src/api/DigitalSecurityCamera1Device.h'>DigitalSecurityCamera1Device.h</a>
</li><li><a href='http://code.google.com/p/upnpx/source/browse/trunk/src/upnp/DigitalSecurityCamera1Device.m'>DigitalSecurityCamera1Device.m</a></li></ul>

<br>

6. Add the new device to the Device Factory<br>
<ul><li>Check the device urn; for our example, you find it in the device template specifications under <b>2.1. Device Type</b>: urn:schemas-upnp-org:device:DigitalSecurityCamera:1</li></ul>

<ul><li>Add the Device to the <a href='http://code.google.com/p/upnpx/source/browse/trunk/src/upnp/DeviceFactory.m'>Device Factory</a></li></ul>

<pre><code>...<br>
<br>
}else if([[ssdp urn] isEqualToString:@"urn:schemas-upnp-org:device:DigitalSecurityCamera:1"]){<br>
      device =  [[DigitalSecurityCamera1Device alloc] initWithSSDPDevice:ssdp];<br>
<br>
...<br>
</code></pre>

<br><br>

<b>Congratulations, You are done</b>; the device should be ready to be used. If you think the device you created is a useful addition to the upnpx stack and you want it to be part of the open-source project, please email at : bruno.keymolen@gmail.com<br>
.