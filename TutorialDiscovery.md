## 1. Discovery

> _{UPnP specifications: "Through discovery, control points find interesting device(s)."}_

During Discovery we will search for any UPnP device on the local network. upnpx implements the SSDP protocol (Simple Service Discovery Protocol) and maintains an in-memory database of all devices on the network, it  will automatically update this database when new devices are added or removed.
Your code can read the database and get notifications when an update is done.

Check the project [./upnpx/projects/xcode3/upnpxdemo/upnpxdemo.xcodeproj](http://code.google.com/p/upnpx/source/browse/#svn%2Ftrunk%2Fprojects%2Fxcode3%2Fupnpx%2Fupnpx.xcodeproj) to see an example of a functional ssdp implementation:

![https://raw.githubusercontent.com/wiki/ashish1405/upnpx/images/ssdpscreen.png](https://raw.githubusercontent.com/wiki/ashish1405/upnpx/images/ssdpscreen.png)

Basically, there are 3 steps to complete to implement SSDP:

<br>

1. Implement the Interface <a href='http://code.google.com/p/upnpx/source/browse/trunk/src/api/UPnPDB.h'>UPnPDBObserver</a>:<br>
<br>
<a href='http://code.google.com/p/upnpx/source/browse/trunk/projects/xcode3/upnpxdemo/Classes/RootViewController.h'>RootViewController.h</a>:<br>
<pre><code>#import "UPnPDB.h"<br>
<br>
@interface RootViewController : UITableViewController &lt;UPnPDBObserver&gt;{<br>
	NSArray *mDevices; //BasicUPnPDevice*<br>
}<br>
<br>
<br>
//protocol UPnPDBObserver<br>
-(void)UPnPDBWillUpdate:(UPnPDB*)sender;<br>
-(void)UPnPDBUpdated:(UPnPDB*)sender;<br>
</code></pre>

<br>

2. Get a pointer to the discovery database via the <a href='http://code.google.com/p/upnpx/source/browse/trunk/src/api/UPnPManager.h'>UPnPManager</a>, register yourself as an observer and tell the SSDP implementation to search for devices by calling  <a href='http://code.google.com/p/upnpx/source/browse/trunk/src/api/SSDPDB_ObjC.h'>searchSSDP</a>:<br>
<br>
<a href='http://code.google.com/p/upnpx/source/browse/trunk/projects/xcode3/upnpxdemo/Classes/RootViewController.m'>RootViewController.m</a>:<br>
<pre><code>- (void)viewDidLoad {<br>
    [super viewDidLoad];<br>
<br>
    // Uncomment the following line to display an Edit button in the navigation bar for this view controller.<br>
    // self.navigationItem.rightBarButtonItem = self.editButtonItem;<br>
<br>
    UPnPDB* db = [[UPnPManager GetInstance] DB];<br>
    <br>
    mDevices = [db rootDevices]; //BasicUPnPDevice<br>
    [mDevices retain];<br>
<br>
    [db addObserver:(UPnPDBObserver*)self];<br>
    <br>
    //Optional; set User Agent<br>
    [[[UPnPManager GetInstance] SSDP] setUserAgentProduct:@"upnpxdemo/1.0" andOS:@"OSX"];<br>
    <br>
    //Search for UPnP Devices <br>
    [[[UPnPManager GetInstance] SSDP] searchSSDP];      <br>
    <br>
    self.title = @"upnpx demo";<br>
}<br>
</code></pre>

<br>

3. Implement the <a href='http://code.google.com/p/upnpx/source/browse/trunk/src/api/UPnPDB.h'>UPnPDBObserver</a> callback functions:<br>
<pre><code>//protocol UPnPDBObserver<br>
-(void)UPnPDBWillUpdate:(UPnPDB*)sender{<br>
    NSLog(@"UPnPDBWillUpdate %d", [mDevices count]);<br>
}<br>
<br>
-(void)UPnPDBUpdated:(UPnPDB*)sender{<br>
    NSLog(@"UPnPDBUpdated %d", [mDevices count]);<br>
}<br>
</code></pre>

<br>

The above code is all what is needed to search for UPnP devices on the Local Network. The NSArray mDevices contains a <a href='http://code.google.com/p/upnpx/source/browse/trunk/src/api/BasicUPnPDevice.h'>BasicUPnPDevice</a> Instance per found device. The upnpx stack will automatically keep track of any changes (device add, remove, update) and the UPnPDBUpdated functions will be called whenever such changes are discovered.<br>
<br>
There is little extra coding to be done in order to fill in an UITableView to display the found UPnP devices on the iPhone UI.<br>
<br>
Check the <a href='http://code.google.com/p/upnpx/source/browse/#svn%2Ftrunk%2Fprojects%2Fxcode3%2Fupnpx%2Fupnpx.xcodeproj'>upnpxdemo</a> project for the full implementation.<br>
<br>
<br><br>

Next <a href='TutorialDescription.md'>Step 2. Description</a>