**NOTE** If you want to run it on your desktop, you can directly download desktop binaries [here](https://github.com/pliablepixels/zmNinja#desktop-platforms) and if you want it for Android/iOS you can get from the play/appstore. This is only for those who _want_ to run from source.

> Note: If you are building from source, you are mostly on your own. I have very limited time to debug environment differences/package differences between what I have and what you may have. I'm not a nodejs/grunt etc expert and stuff seems to change all the time.

Version note: The code is compiled using the following versions of tools. **If you are using newer versions of ionic the code may not compile - I don't have the time to upgrade yet. Finally, if you choose to go the source route, I expect you to spend a lot of time yourself debugging first before you create an issue. Even if you do create an issue, I have very limited bandwidth to debug source compilation issues for you.** Thanks.

Also note that more recent versions of the toolchain can cause memory consumption errors as reported [here](https://github.com/pliablepixels/zmNinja/issues/212), so its important, that you use exactly these versions listed below.

```
$ ionic -v
2.0.0-beta.32

$ionic info
Your system information:

Cordova CLI: 6.1.1
Gulp version:  CLI version 3.9.1
Gulp local:   Local version 3.9.1
Ionic Framework Version: 2.0.0-beta.10
Ionic CLI Version: 2.0.0-beta.32
Ionic App Lib Version: 2.0.0-beta.18
ios-deploy version: Not installed
ios-sim version: 5.0.2 
OS: Mac OS X El Capitan
Node Version: v5.11.0
Xcode version: Xcode 7.3.1 Build version 7D1014

```
For Android, you will need Android Tools and Java
```
$java -version
java version "1.8.0_91"
Java(TM) SE Runtime Environment (build 1.8.0_91-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.91-b14, mixed mode)

```

## 1. Common steps - Desktop/Android/iOS

**Step 1:** install node.js

For Ubuntu:
```bash
sudo apt-get install curl
curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs
```

For other systems:
Just download [NodeJS](https://nodejs.org) and install it 

Note that if you land up into issues running the app, specifically, if you see the app consuming all available memory on the device, you may need to downgrade nodeJS to the version mentioned. To do so you can follow these instructions: [change node version](http://stackoverflow.com/questions/7718313/how-to-change-to-an-older-version-of-node-js) 

**Step 2:** install cordova and ionic
```bash
sudo npm install -g cordova ionic@beta # this install ionic2
```

If you get a newer version, you should adjust your cordova version to the mentioned version above in order to be able to successfully compile zmNinja. To change the version you can follow these instructions: [change cordova version](https://iphonedevlog.wordpress.com/2014/06/25/updating-and-reverting-to-different-cordova-phonegap-versions)

**Step 3:** download zmNinja
```bash
git clone --depth 1 https://github.com/pliablepixels/zmNinja.git
```

**Step 4:** configure zmNinja and get all required plugins
```bash
cd zmNinja
sudo npm install
sudo npm install -g gulp
sudo npm install node-sass
ionic state restore # this may take time, grab a coffee
```

Note that when you do ``ionic state restore`` it will all android and iOS directories too. You need to do this step even if you run it in desktop. 

**Step 5:** configure zmNinja for push notification (optional)

If you want to enable zmNinja to receive push notification, you have to install the phonegap-plugin-push.
```
cordova plugin add phonegap-plugin-push --variable SENDER_ID=XXXXX
```

Where the XXXXXXX in SENDER_ID="XXXXXXX" maps to the project number in the Google Developer Console. If you are not creating an Android application you can put in anything for this value. 

##2. Making an iOS build
**Note:** You need to be doing this on a mac, with Xcode and the SDK installed
To compile a debug build for iOS:

```bash
ionic build ios
```
This does not produce an iOS ready ipa. What you need to do then is to open `platforms/ios/zmNinja.xcodeproj`
in Xcode. Then go to Project -> General, enable all these options as below and the compile and deploy on your device
![](http://www.pbase.com/arjunrc/image/160606356/medium.jpg). Make sure you use your provisioning profiles.

### Troubleshooting

If you're using the push plugin with a cordova version < 4.0.0 you'll get a linkage error when building zmNinja. 
```
ld: '<file.o>' does not contain bitcode. You must rebuild it with bitcode enabled (Xcode setting ENABLE_BITCODE), obtain an updated library from the vendor, or disable bitcode for this target. for architecture arm64 clang: error: linker command failed with exit code 1 (use -v to see invocation)
```
To get around this error, you'll have to disable bitcode for your zmNinja project as described in this stackoverflow answer: [Disable bitcode in XCode](http://stackoverflow.com/a/32466484/41679)

##3. Making an Android build
**Note:** You need to have the [Android SDK and build tools](https://developer.android.com/studio/index.html) installed. 

To compile a debug build for Android:

```bash
ionic build android
```

If this complains of missing SDKs, you need to install the SDK version it requests
This should produce an APK file. To install it on your phone over adb, you'd do something like

```bash
adb install -r platforms/android/build/outputs/apk/android-armv7-debug.apk
```

##3. Running it on a desktop
zmNinja can also run inside your browser as a desktop app. 
Note, if you are facing issues with http/https requests failing, I'd recommend you go the electron way. My desktop binaries are built using electron. Its a bit of a pain to set up but once done, you can just use my `make_desktop` script to keep building new versions. Instructions [HERE](https://github.com/pliablepixels/zmNinja/wiki/Building-zmNinja-from-source-with-Electron). 

**Step 1**: Set up the proxy redirect

 edit `ionic.config.json` and the in the line that says

```
"proxyUrl": "http://server/zm",
```
replace ``server`` with your ZM hostname or IP. Note that if you are using SSL its important that the hostname matches the common name you used when generating the certificate. For example, if you used a common name of _myserver.ddns.net_ and then specified its IP here, SSL would fail.

What we are doing here is telling ionic to proxy requests to ZM via a proxy server - this is needed so that SSL as well as API authentication works. Plus this is needed to avoid CORS problems in desktops

**Step 2:** Run with it!

Simply do a (while inside the zmNinja root directory)

```bash
ionic serve 
-or-
ionic serve -c # to display console logs in the terminal - recommended to debug and figure out what's going wrong
```

Enjoy.