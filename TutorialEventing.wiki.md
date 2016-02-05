## 4. Eventing

> _{UPnP specifications: "Through eventing, control points listen to state changes in device(s)."}_


1. Implement the Interface : BasicUPnPServiceObserver, declared in  [BasicUPnPService.h](http://code.google.com/p/upnpx/source/browse/trunk/src/api/BasicUPnPService.h)
```
@protocol BasicUPnPServiceObserver
-(void)UPnPEvent:(BasicUPnPService*)sender events:(NSDictionary*)events;
@end
```

<br><br>

2. Register your Class as an Observer (be sure to do this only once)<br>
<pre><code>if([[self avTransportService] isObserver:(BasicUPnPServiceObserver*)self] == NO){<br>
	[[self avTransportService] addObserver:(BasicUPnPServiceObserver*)self]; //Lazy observer attach<br>
}<br>
</code></pre>

<br><br>

3. Receive the events<br>
<br>
<a href='http://www.upnp.org/specs/av/UPnP-av-AVTransport-v1-Service.pdf'>UPnP-av-AVTransport-v1-Service.pdf</a>
<pre><code>//BasicUPnPServiceObserver<br>
-(void)UPnPEvent:(BasicUPnPService*)sender events:(NSDictionary*)events{<br>
	if(sender == [self avTransportService]){<br>
		NSString *newState = [events objectForKey:@"TransportState"];<br>
	<br>
		if([newState isEqualToString:@"STOPPED"]){<br>
                    //Do your stuff, play next song etc...<br>
		}<br>
	}<br>
}<br>
<br>
</code></pre>

<br><br>

Next <a href='TutorialPresentation.md'>Step 5. Presentation</a>