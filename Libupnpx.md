## Use libupnpx in your own iPhone projects

<br>

<font color='red'><b>Note on Xcode 4 and XCode 3.2.6, 3.2.5</b></font>

This page demonstrates how to add the library libupnp.a into an <b>Xcode 3.2.2</b> project. Linking against static libraries is somewhat changed in <b>Xcode 4</b> and <b>Xcode 3.2.6</b>, refer to online documentation to find the details of linking to a static library for your version of Xcode.<br>
<br>
I can advise the following links:<br>
<ul><li><i><b>Xcode 3.2.6</b></i> : <a href='http://www.clintharris.net/2009/iphone-app-shared-libraries/'>Easy, Modular Code Sharing Across iPhone Apps: Static Libraries and Cross-Project References</a>
</li><li><i><b>Xcode 4</b></i> : <a href='http://blog.carbonfive.com/2011/04/04/using-open-source-static-libraries-in-xcode-4'>using-open-source-static-libraries-in-xcode-4</a></li></ul>



Basically, the same steps have to be done:<br>
<ul><li>build upnpx<br>
</li><li>set the header paths to the API<br>
</li><li>link against the C++ Standard Libraries (stdc++)<br>
</li><li>set the 'Other Linker Flags'  <b>-all_load</b>; see <a href='http://developer.apple.com/library/mac/#qa/qa1490/_index.html'>here</a> for an explanation of this flag<br>
</li><li>link the libupnpx.a into your project.</li></ul>

Check the project <a href='http://code.google.com/p/upnpx/source/browse/#svn%2Ftrunk%2Fprojects%2Fxcode4%2Fupnpxdemo.xcworkspace'>upnpxdemo.xcworkspace</a> for an Xcode 4 project example.<br>
<br>
Appart from the Initial project setup, there are no differences using the upnpx stack API between Xcode 3, XCode 3.2.6 and Xcode 4 projects or iPhone, iPad, iOS and Mac OS X targets. All examples should work in all environments and/or for all targets.<br>
<br>
<br>


<b>Xcode 3.2.2</b>

During the tutorial we use the project <a href='http://code.google.com/p/upnpx/source/browse/#svn%2Ftrunk%2Fprojects%2Fxcode3%2Fupnpx%2Fupnpx.xcodeproj'>./upnpx/projects/xcode3/upnpxdemo/upnpxdemo.xcodeproj</a> as example code.<br>
<br>
This is a "Navigation Based" application and in order to link libupnpx.a with it the following steps where done:<br>
<br>
<br><br>

<b>1. Create a navigation based application:</b>

<img src='https://raw.githubusercontent.com/wiki/ashish1405/upnpx/images/navapp.png' />

<br><br>

<b>2. Drag libupnpx.a to the frameworks folder of your project (do not choose copy when asked)</b>

<img src='https://raw.githubusercontent.com/wiki/ashish1405/upnpx/images/draglibupnpx.png' />

<br><br>

<b>3. Set the libupnpx header include paths</b>

<img src='https://raw.githubusercontent.com/wiki/ashish1405/upnpx/images/includepaths.png' />

<br><br>

<b>4. Link against stdc++ and set the <a href='http://developer.apple.com/library/mac/#qa/qa1490/_index.html'>-all_load</a> linker flag</b>

<img src='https://raw.githubusercontent.com/wiki/ashish1405/upnpx/images/linkstdc.png' />

<br><br>

<b>5. Select a compatible scheme with the one used while building the libupnpx.a library</b>
<ul><li>example: "Simulator 3.2 | Debug</li></ul>

<img src='https://raw.githubusercontent.com/wiki/ashish1405/upnpx/images/scheme.png' />