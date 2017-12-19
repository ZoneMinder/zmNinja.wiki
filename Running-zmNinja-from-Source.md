<!-- TOC -->

- [Install Dependencies - needed for all platforms](#install-dependencies---needed-for-all-platforms)
    - [Install NodeJS](#install-nodejs)
    - [Install cordova, ionic, and bower](#install-cordova-ionic-and-bower)
- [Download zmNinja](#download-zmninja)
- [Configure build configure zmNinja and get all required plugins](#configure-build-configure-zmninja-and-get-all-required-plugins)
- [Making an iOS build](#making-an-ios-build)
- [Making an Android build](#making-an-android-build)
- [Making a desktop build](#making-a-desktop-build)
    - [Set up desktop dependencies](#set-up-desktop-dependencies)
    - [First time setup](#first-time-setup)
    - [Make the desktop build](#make-the-desktop-build)
    - [Running desktop builds](#running-desktop-builds)
    - [Subsequent builds](#subsequent-builds)
- [Troubleshooting](#troubleshooting)

<!-- /TOC -->


**NOTE** If you want to run it on your desktop, you can directly download desktop binaries [here](https://github.com/pliablepixels/zmNinja#desktop-platforms) and if you want it for Android/iOS you can get from the play/appstore. This is only for those who _want_ to run from source.

> Note: If you are building from source, you are mostly on your own. I have very limited time to debug environment differences/package differences between what I have and what you may have. I'm not a nodejs/grunt etc expert and stuff seems to change all the time.

Version note: The code is compiled using the following versions of tools. **If you are using newer versions of ionic the code may not compile - I don't have the time to upgrade yet. Finally, if you choose to go the source route, I expect you to spend a lot of time yourself debugging first before you create an issue. Even if you do create an issue, I have very limited bandwidth to debug source compilation issues for you.** Thanks.


```
cli packages: (/usr/local/lib/node_modules)

    @ionic/cli-utils  : 1.19.0
    ionic (Ionic CLI) : 3.19.0

global packages:

    cordova (Cordova CLI) : 7.1.0 
    Gulp CLI              : CLI version 3.9.1 Local version 3.9.1

local packages:

    Cordova Platforms : android 6.3.0 ios 4.5.4
    Ionic Framework   : ionic1 1.3.5

System:

    Android SDK Tools : 26.1.1
    ios-deploy        : 1.9.2 
    Node              : v8.6.0
    npm               : 5.3.0 
    OS                : macOS High Sierra
    Xcode             : Xcode 9.2 Build version 9C40b 

Environment Variables:

    ANDROID_HOME : /Users/pp/Library/Android/sdk/

Misc:

    backend : legacy

```

## Install Dependencies - needed for all platforms

### Install NodeJS

For Ubuntu/Linux:
```bash
sudo apt-get install curl
curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs
```

For other systems:
Just download [NodeJS](https://nodejs.org) and install it 


### Install cordova, ionic, and bower
```bash
npm install -g cordova@7.1.0 ionic bower # this installs ionic2, bower, and the version of cordova specified above
```

And some more:
```bash 
npm install -g gulp
npm install node-sass
npm install async
npm install jshint
```

(Note you may need to do `sudo` depending on how your system is set up. It's [better you don't](https://johnpapa.net/how-to-use-npm-global-without-sudo-on-osx/), but if you must, well, you must)

If you get a newer version, you should adjust your cordova version to the mentioned version above in order to be able to successfully compile zmNinja. To change the version you can follow these instructions: [change cordova version](https://iphonedevlog.wordpress.com/2014/06/25/updating-and-reverting-to-different-cordova-phonegap-versions)

## Download zmNinja
```bash
git clone --depth 1 https://github.com/pliablepixels/zmNinja.git
```

## Configure build configure zmNinja and get all required plugins
```bash

cd zmNinja
npm install
bower install
cordova prepare
```

You may see an error related to `org.devgeeks.Canvas2ImagePlugin`. To fix that:

```
cordova plugin add https://github.com/flache/Canvas2ImagePlugin --nofetch
```



## Making an iOS build
Note: You need to be doing this on a mac, with Xcode and the SDK installed

To compile a debug build for iOS:
```bash
 ionic cordova platform add ios # if not added already
 ionic cordova build ios
```
If this results in a missing provisioning profile error, load up `platforms/ios/zmNinja.xcworkspace` and assign it a code signing profile. I'm going light on details, because I assume you are a developer. 

This does not produce an iOS ready ipa. What you need to do then is to open `platforms/ios/zmNinja.xcworkspace`
in Xcode, and run (after making sure your options are ok - orientation/push notifications in capabilities)

## Making an Android build

Note that you need the [Android SDK](http://developer.android.com/sdk/index.html) installed and configured properly for this to work.

```bash
 ionic cordova platform add android # if not added already
 ionic cordova build android
```


If this complains of missing SDKs, you need to install the SDK version it requests
This should produce an APK file. To install it on your phone over adb, you'd do something like

```bash
adb install -r platforms/android/build/outputs/apk/android-armv7-debug.apk
```

## Making a desktop build

I use [electron](https://electron.atom.io) to build the desktop app. 

### Set up desktop dependencies

```bash
 npm install -g electron
 npm install -g asar
```
Make sure `electron` is installed. You should be able to do a `which electron`

Also make sure `unzip` and `wget` tools are installed in your system.

### First time setup
If this is the first time you are building a desktop version, you need to download electron images
for various platforms. There is a helper script called `prepare_desktop.sh` that you can run. This creates
a directory called `desktop` inside your zmNinja directory. It currently downloads all supported platforms.


```bash
./prepare_desktop.sh
```

This will download a bunch of files. If completed successfully, you can proceed to the next step.

### Make the desktop build
Once you are done with `prepare_desktop.sh`, you can do a `./make_destop.sh`. This will actually build images for all platforms.

### Running desktop builds
`cd` into the desktop directory and run whichever port you want

### Subsequent builds
You need to `./make_desktop.sh` each time you make changes.

## Troubleshooting
Lots of things can go wrong.
* Please make sure you don't post issues about why your own build is not working - please figure it out
* Look carefully at error messages 

