* Clone this repo
* Inside the repo replace the contents of $IOS_SDK/dependencies/packages with the contents of https://github.com/Mobicents/restcomm-ios-sdk/releases/download/v.0.0.3/packages-0.0.1.tar.bz2 (so that you get all the binary dependencies in place that aren't part of the repo)
* Open iOS SDK Xcode project from $IOS_SDK/RestCommClient/RestCommClient.xcodeproj and build it **using the custom 'UniversalLib' target** (this should place the library + includes where our sample App in the next step will find them)

For 1st test with Hello World sample App:
* Open Hello World sample Xcode project from $IOS_SDK/Samples/restcomm-helloworld/restcomm-helloworld.xcodeproj
* Open file ViewController.mm source file within Hello World, search for string 'CHANGEME' and perform required changes in the instance IP
* Build and run Hello World in the simulator or device (I think you need a subscription in the Apple Developer program to test on a device :()
* When pressing Dial you should hear the announcement (with around 4-5 secs delay)

For 2st test with Messenger sample App:
* Open Messenger sample Xcode project from $IOS_SDK/Samples/restcomm-messenger/restcomm-helloworld.xcodeproj
* Build and run it
* Goto to Settings tab, leave AOR as-is and set Domain to the IP address of the RestComm instance (no port here)
* Return to main tab and set the Number field to the full URI of the destination your want to reach in the RestComm instance

Prerequisites:
* OSX with Xcode 6.*