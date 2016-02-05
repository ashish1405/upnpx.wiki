## Build libupnpx.a

Before using the library you have to build the upnpx static library **libupnpx.a**


**1. open the desired project with Xcode**
  * for xcode 3.n, use: [./upnpx/projects/xcode3/upnpx/upnpx.xcodeproj](http://code.google.com/p/upnpx/source/browse/#svn%2Ftrunk%2Fprojects%2Fxcode3%2Fupnpx%2Fupnpx.xcodeproj)

![https://raw.githubusercontent.com/wiki/ashish1405/upnpx/images/locate_project.png](https://raw.githubusercontent.com/wiki/ashish1405/upnpx/images/locate_project.png)

<br><br>
<b>2. select the scheme</b>
<ul><li>example: "Simulator 3.2 | Debug</li></ul>

<img src='https://raw.githubusercontent.com/wiki/ashish1405/upnpx/images/scheme.png' />

<br><br>
<b>3. Build</b>
<ul><li>The result is the upnpx static library: <b>libupnpx.a</b> (the location of the file depends on the chosen project and scheme)</li></ul>

<img src='https://raw.githubusercontent.com/wiki/ashish1405/upnpx/images/build_result.png' />