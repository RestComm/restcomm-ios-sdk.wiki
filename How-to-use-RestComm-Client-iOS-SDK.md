* Download and extract 0.0.2 pre-release bundle from https://github.com/Mobicents/restcomm-ios-sdk/releases/download/v0.0.2/restcomm-ios-sdk-0.0.2.tar.bz2
* Open iOS SDK Xcode project from $IOS_SDK/RestCommClient/RestCommClient.xcodeproj and build it **using the custom 'UniversalLib' target** (this should place the library + includes where our sample App in the next step will find them)
* Open Hello World sample Xcode project from $IOS_SDK/Samples/hello-world/restcomm-helloworld.xcodeproj
* Open file ViewController.mm source file within Hello World, search for string 'CHANGEME' and perform required changes in the instance IP
* Build and run Hello World in the simulator or device (I think you need a subscription in the Apple Developer program to test on a device :()

Prerequisites:
* OSX with Xcode 6.*