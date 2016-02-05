## 2. Description

> _{UPnP specifications: "For the control point to learn more about the device and its capabilities, or to interact with the device, the control point MUST retrieve a **description** of the device and its capabilities from the URL provided by the device in the discovery message."}_

**upnpx** does the description step in the background so that integrators do not have to deal with it.
The [BasicUPnPDevice](http://code.google.com/p/upnpx/source/browse/trunk/src/api/BasicUPnPDevice.h) pointers we get from the [UPnPDB](http://code.google.com/p/upnpx/source/browse/trunk/src/api/UPnPDB.h) during [Step 1. Discovery](TutorialDiscovery.md) already contains the device description and capabilities. upnpx did the necessary HTTP requests and parsed the Device and Service Description XML's for all 'known' Devices found during the SSDP Discovery.

Check the Factory [DeviceFactory.m](http://code.google.com/p/upnpx/source/browse/trunk/src/upnp/DeviceFactory.m) for a list of current supported devices. This list can quite easily be extended with the help of the automated code generator [scpdcodegenerator.xcodeproj](http://code.google.com/p/upnpx/source/browse/#svn%2Ftrunk%2Fprojects%2Fscpdcodegenerator%2Fscpdcodegenerator.xcodeproj) which takes scdp XML descriptions, from the UPnP standard, as input. See [Add new device](http://code.google.com/p/upnpx/wiki/TutorialNewDevice).

Since the UPnPDB only returns the device base class [BasicUPnPDevice](http://code.google.com/p/upnpx/source/browse/trunk/src/api/BasicUPnPDevice.h) you need to implement a little logic to get access to the higher level device classes, the trick is to check the type and to cast the base class. See the following sample:

```
//In this example we are interested in MediaServer1Devices
- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath {

    BasicUPnPDevice *device = [mDevices objectAtIndex:indexPath.row];
    if([[device urn] isEqualToString:@"urn:schemas-upnp-org:device:MediaServer:1"]){
        MediaServer1Device *server = (MediaServer1Device*)device;
        //We are ready to call control-methods on the server device
    }
	
}
```
[MediaServer1Device](http://code.google.com/p/upnpx/source/browse/trunk/src/api/MediaServer1Device.h)

This step is in fact quite easy, all you have to know it that upnpx give you instances of Devices, including description and capabilities, in the form of [BasicUPnPDevice](http://code.google.com/p/upnpx/source/browse/trunk/src/api/BasicUPnPDevice.h) base classes and that you need to cast them to the actual device class in order to be ready for the next step.

Next [Step 3. Control ](TutorialControl.md)