## 3. Control

> _{UPnP specifications: "Through control, control points invoke actions on devices and poll for values."}_

This is an interesting step since we actually will read and set device properties. Example for [MediaServer](http://code.google.com/p/upnpx/source/browse/trunk/src/api/MediaServer1Device.h) devices we will be able to query the media on the device in different ways, browse, search, get icons etc. And for example for [MediaRenderers](http://code.google.com/p/upnpx/source/browse/trunk/src/api/MediaRenderer1Device.h) we will have methods to play content, pause, change volume etc.

The exact capabilities for a device are defined by the UPnP Standard or by the vendor, upnpx provide an Objective-C interface for such specified service functions.
<br><br>

<b>Example: MediaServer1</b>

This section demonstrates how to write a MediaServer control in order to browse its media data.<br>
<br>
Screenshots from <a href='http://code.google.com/p/upnpx/source/browse/trunk/projects/#projects%2Fxcode3%2Fupnpxdemo'>upnpxdemo.xcodeproj</a>

<img src='http://upnpx.googlecode.com/svn/wiki/images/demo_screen_1.png' />
<img src='http://upnpx.googlecode.com/svn/wiki/images/demo_screen_3.png' />


<br><br>
The first thing to do is to take look at the MediaServer-v1 device specifications, these are defined in the following template: <a href='http://www.upnp.org/specs/av/UPnP-av-MediaServer-v1-Device.pdf'>http://www.upnp.org/specs/av/UPnP-av-MediaServer-v1-Device.pdf</a>

UPnP devices expose Actions and Events through services, so you need to find and choose the desired Service Type that offers the functionality you want to achieve.<br>
<br>
For our example <a href='http://www.upnp.org/specs/av/UPnP-av-MediaServer-v1-Device.pdf'>MediaServer:1</a> the supported Service Types are listed under "2.2 Device Model":<br>
<table><thead><th> ContentDirectory:1.0 </th><th> <a href='http://www.upnp.org/specs/av/UPnP-av-ContentDirectory-v1-Service.pdf'>UPnP-av-ContentDirectory-v1-Service.pdf</a> </th></thead><tbody>
<tr><td> ConnectionManager:1.0 </td><td> <a href='http://www.upnp.org/specs/av/UPnP-av-ConnectionManager-v1-Service.pdf'>UPnP-av-ConnectionManager-v1-Service.pdf</a> </td></tr>
<tr><td> AVTransport:1.0      </td><td> <a href='http://www.upnp.org/specs/av/UPnP-av-AVTransport-v1-Service.pdf'>UPnP-av-AVTransport-v1-Service.pdf</a>           </td></tr></tbody></table>

<br><br>
After examining the specifications you will see that the <a href='http://www.upnp.org/specs/av/UPnP-av-ContentDirectory-v1-Service.pdf'>ContentDirectory:1.0</a> service offers an Action, under <b>2.7.4. Browse</b>, to browse the data on a device.<br>
<br>
The <b>Browse</b> action defines a set of input and output parameters, read the specifications to understand their meaning. upnpx implements the <b>Browse</b> action  (as well as all other Actions) with the exact same parameters, the usage of the parameters is defined by the specifications.<br>
<br>
<br><br>
Now we decided we need access to the <b>Browse</b> Action, we need to find out how to achieve this in upnpx. Well, like the other things, it is not too difficult, call it easy.<br>
<br>
1. First you need the <a href='http://code.google.com/p/upnpx/source/browse/trunk/src/api/MediaServer1Device.h'>MediaServer1Device</a> pointer you got from <a href='TutorialDescription.md'>Step 2. Description</a>.<br>
<br>
<pre><code>...<br>
BasicUPnPDevice *device = [mDevices objectAtIndex:indexPath.row];<br>
    if([[device urn] isEqualToString:@"urn:schemas-upnp-org:device:MediaServer:1"]){<br>
        MediaServer1Device *server = (MediaServer1Device*)device;<br>
        //We are ready to call control-methods on the server device<br>
    }<br>
...<br>
</code></pre>

2. The <a href='http://code.google.com/p/upnpx/source/browse/trunk/src/api/MediaServer1Device.h'>MediaServer1Device</a> defines 3 properties to access the Services.<br>
<pre><code>-(SoapActionsAVTransport1*)avTransport;<br>
-(SoapActionsConnectionManager1*)connectionManager;<br>
-(SoapActionsContentDirectory1*)contentDirectory;<br>
</code></pre>

Use the one you need, in our case it is <code>[server contentDirectory]</code>

3. Call the desired Actions. All actions defined in <a href='http://www.upnp.org/specs/av/UPnP-av-ContentDirectory-v1-Service.pdf'>ContentDirectory:1.0</a> are available as Methods in the <a href='http://code.google.com/p/upnpx/source/browse/trunk/src/api/SoapActionsContentDirectory1.h'>SoapActionsContentDirectory1</a> class.<br>
<br>
In our case we want to use the, somewhat complexer, <b>BrowseWithObjectID</b> Action. Note that upnpx follows the Objective-C conventions and add the name of the first argument as a postfix to the method (Action) name : <b>Browse <i>WithObjectID</i></b>
<pre><code>-(int)BrowseWithObjectID:(NSString*)objectid BrowseFlag:(NSString*)browseflag Filter:(NSString*)filter StartingIndex:(NSString*)startingindex RequestedCount:(NSString*)requestedcount SortCriteria:(NSString*)sortcriteria OutResult:(NSMutableString*)result OutNumberReturned:(NSMutableString*)numberreturned OutTotalMatches:(NSMutableString*)totalmatches OutUpdateID:(NSMutableString*)updateid;<br>
</code></pre>

This is an example from <a href='http://code.google.com/p/upnpx/source/browse/trunk/projects/#projects%2Fxcode3%2Fupnpxdemo'>upnpxdemo.xcodeproj</a> that demonstrates how to handle the input and output parameters (the output parameters need to be of the type NSMutableString, when the function returns they contain the requested data):<br>
<pre><code>    //Allocate NSMutableString's to read the results<br>
    NSMutableString *outResult = [[NSMutableString alloc] init];<br>
    NSMutableString *outNumberReturned = [[NSMutableString alloc] init];<br>
    NSMutableString *outTotalMatches = [[NSMutableString alloc] init];<br>
    NSMutableString *outUpdateID = [[NSMutableString alloc] init];<br>
    <br>
    [[m_device contentDirectory] BrowseWithObjectID:m_rootId BrowseFlag:@"BrowseDirectChildren" Filter:@"*" StartingIndex:@"0" RequestedCount:@"0" SortCriteria:@"+dc:title" OutResult:outResult OutNumberReturned:outNumberReturned OutTotalMatches:outTotalMatches OutUpdateID:outUpdateID];  <br>
        <br>
    ... &lt;snip&gt;...<br>
<br>
    [outResult release];<br>
    [outNumberReturned release];<br>
    [outTotalMatches release];<br>
    [outUpdateID release];<br>
</code></pre>


All Actions for all services work in a similar way. Mostly it is enough to call them with the right parameters (check the specs for that) and the device will act on your commands.<br>
<br>
For this demo, the <b>Browse</b> Action returns a somewhat complicated result in <b>outResult</b> in the form of  DIDL Xml. upnpx has some helper code to parse that DIDL result into an array with usable objects:<br>
<br>
<a href='http://code.google.com/p/upnpx/source/browse/trunk/projects/xcode3/upnpxdemo/FolderView.h'>FolderView.h</a>:<br>
<pre><code>@interface FolderView : UITableViewController {<br>
    ...<br>
    NSMutableArray *m_playList; <br>
}<br>
</code></pre>
<a href='http://code.google.com/p/upnpx/source/browse/trunk/projects/xcode3/upnpxdemo/FolderView.m'>FolderView.m</a>:<br>
<pre><code>- (void)viewDidLoad {<br>
    [super viewDidLoad];<br>
<br>
    //Allocate NSMutableString's to read the results<br>
    NSMutableString *outResult = [[NSMutableString alloc] init];<br>
    NSMutableString *outNumberReturned = [[NSMutableString alloc] init];<br>
    NSMutableString *outTotalMatches = [[NSMutableString alloc] init];<br>
    NSMutableString *outUpdateID = [[NSMutableString alloc] init];<br>
    <br>
    [[m_device contentDirectory] BrowseWithObjectID:m_rootId BrowseFlag:@"BrowseDirectChildren" Filter:@"*" StartingIndex:@"0" RequestedCount:@"0" SortCriteria:@"+dc:title" OutResult:outResult OutNumberReturned:outNumberReturned OutTotalMatches:outTotalMatches OutUpdateID:outUpdateID];  <br>
        <br>
    //The collections are returned as DIDL Xml in the string 'outResult'<br>
    //upnpx provide a helper class to parse the DIDL Xml in an Array of usable MediaServer1BasicObject objects<br>
    [m_playList removeAllObjects];<br>
    NSData *didl = [outResult dataUsingEncoding:NSUTF8StringEncoding]; <br>
    MediaServerBasicObjectParser *parser = [[MediaServerBasicObjectParser alloc] initWithMediaObjectArray:m_playList itemsOnly:NO];<br>
    [parser parseFromData:didl];<br>
    [parser release];<br>
    //Playlist contains a collection of usable MediaServer1BasicObject's now. <br>
    //Check the type and cast them to MediaServer1ContainerObject or MediaServer1ItemObject to have full access to the information<br>
    //Example:<br>
    //if([[m_playList objectAtIndex:0] isContainer]){<br>
    //  MediaServer1ContainerObject *container = (MediaServer1ContainerObject*)[m_playList objectAtIndex:0];<br>
    //  ...do something useful with the container<br>
    //}else{<br>
    //  MediaServer1ItemObject *item = (MediaServer1ItemObject*)[m_playList objectAtIndex:0];<br>
    //  ...do something useful with the item<br>
    //}<br>
        <br>
    <br>
    [outResult release];<br>
    [outNumberReturned release];<br>
    [outTotalMatches release];<br>
    [outUpdateID release];<br>
    <br>
    self.title = m_title;<br>
}<br>
</code></pre>


Check the <a href='http://code.google.com/p/upnpx/source/browse/trunk/projects/#projects%2Fxcode3%2Fupnpxdemo'>upnpxdemo</a> project, and especially the <a href='http://code.google.com/p/upnpx/source/browse/trunk/projects/xcode3/upnpxdemo/FolderView.m'>FolderView.m</a>, for the full implementation.<br>
<br>
<br>
Next <a href='TutorialEventing.md'>Step 4. Eventing</a>