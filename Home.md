Welcome to the restcomm-ios-sdk wiki!

### Roadmap

1. Create a RestCommClient iOS library with a similar API to Twilio's that is able to leverage the RestComm REST API in order to trigger a call from Bob to Alice. We will be adding more functionality in the library internals as more modules (i.e. SIP signalling, WebRTC media, etc) are in place **[ Complete ]**
2. Add a SIP module. Port Sofia SIP library to iOS and create an iOS App that is able to register with RestComm, make/receive SIP calls, send/receive 'instant' SIP messages (all these with/without authentication but with no media; just signaling). sofsip-cli project was used as a base and the user is now able to perform the aforementioned actions by sending the commands via a TextBox and a Button (like a cli) **[ Complete ]**
3. Integrate Iteration 1 with Iteration 2, so that the cli part is removed and the SIP functionality is hidden behind the RestCommClient library **[ In Progress ]**
4. Add a media module. WebRTC will be used **[ TODO ]**


### Log

#### Week 9
Mon, August 25th: Started working on sample app utilizing sip_sofia to make a call in the linux box. Once that is ready I will copy paste to the RestCommLib for iOS.

Wed, August 27th: Troubleshoot and fixed xlite in mac to work with US bridge (LinkSys has issues, Twinkle doesn't work with my microphone, etc). Continued work on sample app in linux. Was able to build correctly and setup a working SIP stack. Also was able to send and receive a message (by enhancing a nice howto I found in the sofia site that involved a caller and a callee). Then, worked on receiving an actual call from the LinkSys. Now trying to find how to setup the SDP properly from the called-party; we seem to get the offer but must somehow answer properly in order to go to the next step which is establishing the incoming call.

Sat, August 30th: Moved the libsofia 'user' code from Linux to iOS, by creating a new test project (not complexing things with the RestComLibrary yet), adding the static lib inside it and providing the 'user' code as a separate .c/h module which is used by the View Controller of my Single View application. After solving various issues, I was able to send a SIP message from the iphone to my linux where the 'server' part of the application was running. Next step is fixing some issues such as the sofia event loop taking all the CPU and bringing the whole App to a halt once it runs (just run this code in a separate thread). Also I get get problems when trying to stop the event loop gracefully both in the 'client' and in the 'server'; both need to be fixed

Sun, August 31st: Fixed some issues such as the sofia event loop taking all the CPU and bringing the whole App to a halt once it runs (just ran this code in a separate thread with dispatch_async). Also fixed stopping the event loop gracefully in the 'client' side. Client can now send messages to the server UA fine. Next step is replacing the server UA with restcomm. Need to check with the guys how that's done, since I haven't found a way to interact via SIP message with restcomm. On a side note, the ios (stub) client library I have created doesn't really fit with SIP messages -it is designed to work with voice sessions plus presence, so the design might need some tweaking if we want to include SIP messaging facilities.

TODO: I think I should change the bitbucket repository a bit and instead of having the whole repository just to store the rest comm client project, have it to store multiple subprojects in one repo. For example we could have: 1. the rest comm client project, 2. the test project with the SIP messaging I did last, etc all in a single repo and keep together notes, etc all in the bitbucket. The downside is that I would lose the git functionality of xcode, and work in the console for it, but I don't think its that bad.

#### Week 10

Tue, Sept 2nd: Did some reading on the SIP RFC to refresh the basic functionality. Also, started working on the make call part using lib sofia by investigating sofsip_cli code. The downside with the project is that it uses glib for its event loop and other things. Since I want to avoid any more lgpl dependencies, plus avoid the fuss of making glib build for iOS I need to take it out of the picture and manage to cover the same needs without it. In order to make it easier to decypher the code I need to rebuild sofsip_cli with -O0 flag to avoid optimizations as they get in the way.

Thurs, Sept 4th: Built sofsip_cli with debug symbols and 0 optimizations and started reverse engineering an A calls B scenario. It appears that glib provides some sort of glue for the code, but I don't think such functionality is impossible without it.

Sunday, Sept 7th: Got an answer from Jean, so I left the make call part for a while. I reorganized the projects so that they are all part of a single repo and can be pushed to the github. Pushed to git hub. Started working on the registration part of the iOS App to Restcomm so that I can send a message to the webrtc client.

#### Week 11

Monday, Sept 8th: Moved to the Linux box to implement the registration part as it is much easier to work on. Registration starts fine but we are presented with authentication which needs considerable work.

Tue, Sept 9th: Wrote the code for the authentication but haven't built/tested yet. Read glib documentation to see how it fits with sofsip_cli. Apparently, it is not mandatory for sip sofia to work, although it is mandatory for sofsip_cli. For sofsip_cli it is used probably because it was faster and I think because the media implementations used (gstreamer, etc) are based on glib, so I guess the integration would have been much easier

Wed, Sept 10th: Built and run the authentication code and also messaging seems to be working fine in tcpdump, however, I don't see anything in Alice's window, plus I get some errors in the client console. Also, I did some more reading on WebRTC to get a picture of how we will be using it with this client (I think our client will talk SIP over TCP/UDP with RestComm and RestComm will somehow translate to SIP over websocket?). Also to see if there's WebRTC code that actually runs on iOS in order to prepare for the next phase. There seem to be people who have made it work, although I'm not sure yet how sofia SIP and WebRTC will be combined.

Sat, Sept 13th: Tried Jean's tips and although traffic seems correct and I get a 'Trying' response from RestComm, I don't see anything in WebRTC window, instead when the message is sent the WebRTC window exits from the screen where it waits for messages (notice that making a call to alice/WebRTC from sofsip-cli does work). Sent a mail to the team describing the plan. Started working at porting sofsip-cli without Glib. I started on Linux and thought of replacing GList with std::list but in order to do that I had to compile with g++ instead of gcc and I had numerous issues with the autotools build system. Apparently, sofsip-cli tarball already has configure in place, so if I try to regenerate it from configure.ac, although it works, I then get issues when compiling. What I was able to do was to change the Makefile.am and generate a modified Makefile that uses ssc_sip.cpp instead of ssc_sip.c, but it failed. Read some docs on autotools and tried to troubleshoot but to no avail. Then I thought of just migrating directly to iOS and see if its easier (i.e. put the sofsip-cli code in another staging project), so this is my next step.

Sun, Sept 14th: Resumed work on the Mac. Setup a new staging project and only left the sofsip-cli sources we interested in, in the source. Retried Jean's scenario in Linux and replied back to him. 

#### Week 12

Monday, Sept 15th: Started removing glib from code and turning it to C++ classes where needed, worked mainly in ssc_media.h/c. Most of this module is ready.

Tuesday, Sept 16th: Continue work on removing glib. All modules renamed to cpp in order to compile properly, making progress on syntax errors without glib. Many modules have been removed from the project (gstreamer, nice, etc) as they are not used

Wed, Sept 17th: More work on removing glib. Was able to make it build at last with a few warnings 

Friday, Sept 19th: More work on removing glib. Fixed some warnings, replaced glib signals with a direct call to the closure that should work when there's no media. Once we introduce a media implementation I guess it will need some work to function correctly. Started a quick investigation in case there's an older commit in sofsip-cli repo where there is no glib just in case things go bad. Apparently there are older commits but the most mature of them use glib. First commit of the repos doesn't seem to have a glib dependency BUT: it uses nua_cli.c from the sofia-sip source distribution. The problem is that nua_cli.c is no longer part of the sofia-sip source distribution so it doesn't help much (so I left it there).

Saturday, Sept 20th: Tried doing an actual run of the binary in the iphone and it came up with some issues like STDIN file descriptor broke the su_root_register() invocation, possibly because the STDIN doesn't work like Linux in iOS. Fixed that by using pipes to establish communication from the core iOS app -> sofia sip library that works in separate thread. That way we are able to accomplish thread communication by taking advantage of select() I/O multiplexing which works great. Now the commands are sent from a textbox through the pipe and to sofia. Fixed some runtime bugs and now we can register with authentication and make a call towards Alice finally!

Sunday, Sept 21st: - Was able to receive a call from Alice/webRTC and to send and receive a message from Alice (with authentication). Apparently, the reason I couldn't send a message to Alice earlier was that the message was empty and due to a bug in my code, garbage were sent to Alice/webrtc. Also, confirmed that registrations are refreshed properly. Hence, all the basic functionality of a SIP UAC is in place. We now need to hide it behind our API.

#### Week 13