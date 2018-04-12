<!-- TOC -->

- [Connection/Authentication Issues](#connectionauthentication-issues)
- [Please fix my ZoneMinder issues. If ZoneMinder is not working, neither will zmNinja!](#please-fix-my-zoneminder-issues-if-zoneminder-is-not-working-neither-will-zmninja)
- [0.1. zmNinja 1.2.515 and beyond says "Need API Upgrade" for the 24hr review feature. What does that mean?](#01-zmninja-12515-and-beyond-says-need-api-upgrade-for-the-24hr-review-feature-what-does-that-mean)
- [0.2. Live Streaming  issues](#02-live-streaming--issues)
    - [0.2.1. Summary of "Everything works, but I can't see live feed"](#021-summary-of-everything-works-but-i-cant-see-live-feed)
    - [0.2.2. zmNinja montage does not seem smooth - feeds seem a little delayed compared to ZM console](#022-zmninja-montage-does-not-seem-smooth---feeds-seem-a-little-delayed-compared-to-zm-console)
    - [0.2.3. zmNinja is suddenly showing Red Xs (or green dots) for images - APIs are working, ZM is working and I did not upgrade ZM either!](#023-zmninja-is-suddenly-showing-red-xs-or-green-dots-for-images---apis-are-working-zm-is-working-and-i-did-not-upgrade-zm-either)
    - [0.2.4. zmNinja is showing Red X (or green dots) for live view, but I can see events](#024-zmninja-is-showing-red-x-or-green-dots-for-live-view-but-i-can-see-events)
    - [0.2.5. Everything works! but live streaming does not  in ZMNinja (works in ZoneMinder)](#025-everything-works-but-live-streaming-does-not--in-zmninja-works-in-zoneminder)
    - [0.2.6. I'm seeing Red Xs (or green dots) and none of the above suggestions work](#026-im-seeing-red-xs-or-green-dots-and-none-of-the-above-suggestions-work)
    - [0.2.7. Everything works! but live streaming does not - either in ZoneMinder or ZMNinja](#027-everything-works-but-live-streaming-does-not---either-in-zoneminder-or-zmninja)
- [0.3. I upgraded ZoneMinder to 1.30.2 or above and zmNinja stopped working!](#03-i-upgraded-zoneminder-to-1302-or-above-and-zmninja-stopped-working)
- [0.4. I am running ZM on a custom port. zmNinja is unable to reach my ZoneMinder server but I tried on a regular browser (Firefox/Opera/IE) and it I can reach it](#04-i-am-running-zm-on-a-custom-port-zmninja-is-unable-to-reach-my-zoneminder-server-but-i-tried-on-a-regular-browser-firefoxoperaie-and-it-i-can-reach-it)
- [0.5. The Montage screen is causing issues with my ZM server - I get connection timeout issues or MySQL connection problems](#05-the-montage-screen-is-causing-issues-with-my-zm-server---i-get-connection-timeout-issues-or-mysql-connection-problems)
- [0.6. Everything works! but event viewing does not work - I see question marks](#06-everything-works-but-event-viewing-does-not-work---i-see-question-marks)
- [0.7. The app works great - except it doesn't work on ONE Android phone - works in others!](#07-the-app-works-great---except-it-doesnt-work-on-one-android-phone---works-in-others)
- [0.8. APIs are not working ! ZM console works fine.](#08-apis-are-not-working--zm-console-works-fine)
- [0.9. Everything works when I use LAN IP, but I get "not authenticated" when I use WAN IP](#09-everything-works-when-i-use-lan-ip-but-i-get-not-authenticated-when-i-use-wan-ip)
- [0.10. I use self signed certificates with SSL and zmNinja auth doesn't work! (works with http)](#010-i-use-self-signed-certificates-with-ssl-and-zmninja-auth-doesnt-work-works-with-http)
- [0.11. I have 20 monitors but zmNinja only shows 10](#011-i-have-20-monitors-but-zmninja-only-shows-10)
- [0.12. zmNinja montage screen shows all my monitors, but in Event Montage, I only see 5?](#012-zmninja-montage-screen-shows-all-my-monitors-but-in-event-montage-i-only-see-5)
- [0.13. HTTP Basic Auth is not working](#013-http-basic-auth-is-not-working)
- [0.14. It doesn't work](#014-it-doesnt-work)
- [0.15. My events list is stale - I don't see the latest events](#015-my-events-list-is-stale---i-dont-see-the-latest-events)
- [0.16. I'm using mocord/record and I don't see events without alarms](#016-im-using-mocordrecord-and-i-dont-see-events-without-alarms)
- [0.17. Pan/Tilt/Zoom doesn't work](#017-pantiltzoom-doesnt-work)
- [0.18. What is this Event Server](#018-what-is-this-event-server)
    - [0.18.1. I am using your event server. I get push notifications to my desktop apps, but not my iPhone/Android phone](#0181-i-am-using-your-event-server-i-get-push-notifications-to-my-desktop-apps-but-not-my-iphoneandroid-phone)
    - [0.18.2. It looks like you allow me to modify the frequency of push notifications. Very cool - will it send me all events that I missed if I make the frequency of a monitor event push to say, 600 seconds?](#0182-it-looks-like-you-allow-me-to-modify-the-frequency-of-push-notifications-very-cool---will-it-send-me-all-events-that-i-missed-if-i-make-the-frequency-of-a-monitor-event-push-to-say-600-seconds)
    - [0.18.3. Oooh. I have 20 cameras and I have 15 phones. I've registered push on all of them and I love getting notifications](#0183-oooh-i-have-20-cameras-and-i-have-15-phones-ive-registered-push-on-all-of-them-and-i-love-getting-notifications)
- [0.19. Weird issue. I'm on Android. When I exit the app via the 'back key' or from the menu, I get a "the connection to the server was unsuccessful" error when I start the app again.](#019-weird-issue-im-on-android-when-i-exit-the-app-via-the-back-key-or-from-the-menu-i-get-a-the-connection-to-the-server-was-unsuccessful-error-when-i-start-the-app-again)
- [0.20. Is this free?](#020-is-this-free)
- [0.21. Who are the developers behind this?](#021-who-are-the-developers-behind-this)
- [0.22. Is zmNinja an official ZoneMinder product?](#022-is-zmninja-an-official-zoneminder-product)
- [0.23. I want to donate money](#023-i-want-to-donate-money)
- [0.24. I want to donate time/expertise/code](#024-i-want-to-donate-timeexpertisecode)
- [0.25. How to report errors](#025-how-to-report-errors)

<!-- /TOC -->

## Connection/Authentication Issues

* Most of the issues I've seen so far are because zmNinja cannot reach ZoneMinder
* To make sure there are no connection issues, launch your **phone browser** and try to reach ZoneMinder. If that doesn't work, neither with zmNinja. Many users try to access ZoneMinder from a desktop browser and/or on the same server it is running and forget the phone is a different device!
* If you are using SSL, make sure you read the [SSL section](#010-i-use-self-signed-certificates-with-ssl-and-zmninja-auth-doesnt-work-works-with-http)
* Don't use funky/special characters in passwords - try changing it to a complex password without funky characters and try
* Use the wizard - I've seen many examples of typos when the user thinks they don't have a typo 
* Look at your ZM logs and zmNinja logs - they help isolate the problem 

## Please fix my ZoneMinder issues. If ZoneMinder is not working, neither will zmNinja!

Yeah, look - I understand zmNinja won't work if ZoneMinder web console doesn't work. That being said, I really don't have time to help you debug basic ZoneMinder issues. I only develop the app (zmNinja). If you can't set up ZoneMinder properly, please post your questions in the [ZM forum](https://forums.zoneminder.com). You'll find more qualified people to help you. I don't develop not control ZoneMinder. It's a different set of folks. Now, I'll help you, but only after you have spent sufficient time trying your best and provide sufficient logs of what you have done. Also remember, if you buy zmNinja, I'm happy to refund it anytime - just send me an email. 

In short, I don't have the time to support ZoneMinder install issues - sorry about that

## 0.1. zmNinja 1.2.515 and beyond says "Need API Upgrade" for the 24hr review feature. What does that mean?

You need to update an API file in Zoneminder server. ZoneMinder folks haven't yet made a release with that API change.
To do it manually,simply replace your `EventsController.php` (typically in `/usr/share/zoneminder/www/api/app/Controller`) with the [latest one from Zoneminder master](https://raw.githubusercontent.com/ZoneMinder/ZoneMinder/master/web/api/app/Controller/EventsController.php).

## 0.2. Live Streaming  issues

### 0.2.1. Summary of "Everything works, but I can't see live feed"

*Please* be diligent in reviewing this list. You'd be surprised how many times I've had users tell me 'they have checked this list' only to find out later they skimmed details.

* Your ZoneMinder live view from the web console doesn't work either. If this is the case, fix ZoneMinder first
* Your `cgi-bin` setting in zmNinja is incorrect. Please run the wizard
* You are running zmNinja on Android and you are using Basic Authentication. See [here](#zmninja-is-suddenly-showing-red-xs-or-green-dots-for-images---apis-are-working-zm-is-working-and-i-did-not-upgrade-zm-either)
* You have 'multi-server' configuration enabled and you have done it wrong. Go to ZM Web Console->Options->Servers - if you see any entries there and you don't know what multi-server is, or you don't use it, please disable multi-server
* When trying to view live images, look at your *webserver* error logs - example Apache's `error.log` - see any image/jpg errors? That means you are missing libraries
* You have set up a multi-server install of ZM without knowing you did See [here](#im-seeing-red-xs-or-green-dots-and-none-of-the-above-suggestions-work)
* Look at  zmNinja, ZoneMinder and web server error logs at the time of error - one of them should give more clues. Please send me _all_ the logs if you ask for help
* Read the set of notes below

### 0.2.2. zmNinja montage does not seem smooth - feeds seem a little delayed compared to ZM console

zmNinja does not use `nph-zms` to display live feeds in montage. This is because Chrome only allows a maximum of 6 connections per (sub)domain which means you can't have more than 6 active TCP connections to a single domain at the same time. This also means that you can't display more than 6 monitors together. To avoid this, I use the zoneminder "snapshot" feature that displays a still from the monitor and then refresh it every X seconds (by default X=2 unless you switch to low bandwidth mode. You can change X in developer settings)

### 0.2.3. zmNinja is suddenly showing Red Xs (or green dots) for images - APIs are working, ZM is working and I did not upgrade ZM either!

It seems the latest update of Chrome (v59) broke access if used with basic credentials. The bug report is [here](https://bugs.chromium.org/p/chromium/issues/detail?id=435547#c33)

How this affects you: 
* If you are running zmNinja on Android
* AND your Chrome version shows version 59.x - 61.x (and possibly later versions, unless google engineers patch it)
* AND you are using HTTP Basic Authentication

Then your images won't show. According to Chrome developers, a fix will be posted in v61 of Chrome.

Possible Workarounds:
 * Disable HTTP Basic auth for now
 * Downgrade Chrome
 * Wait for v61 to be released (of Chrome) _and_ hope they fix the bug (I can't control when the fix is provided by Google)
 * Shoot me an email for an interim version of the app that uses crosswalk - it essentially bundles its own browser, but you'll have to delete your existing zmNinja app before you install the new APK and it won't auto upgrade (its a sideloaded app)

### 0.2.4. zmNinja is showing Red X (or green dots) for live view, but I can see events
The chances are very high that you have enabled ZoneMinder's [Multi-Server](http://zoneminder.readthedocs.io/en/stable/installationguide/multiserver.html) option and you entered something like `localhost` in server settings. **DON'T. You can't enter localhost**. If you are not using multi-server, remove any server settings. If you are using multi-server, you need to put in a valid server IP or hostname, not `localhost`. BTW, if you did put in `localhost` you will note that your ZM web console also won't work if you try to launch your browser on a different machine from where ZM is running.

### 0.2.5. Everything works! but live streaming does not  in ZMNinja (works in ZoneMinder) 
* Try to use the wizard. If it fails,
* Go to zmNinja settings and fix your cgi-bin path. the automatic path that is filled in won't work. Here is a hint, go to zoneminder->options->paths and check the value of the cgi-bin path - your zmNinja path will be "base path of your server" + cgi-bin path. 

### 0.2.6. I'm seeing Red Xs (or green dots) and none of the above suggestions work
If you are seeing Red X marks for both live view _and_ events, you likely have a wrong cgi-bin path set in settings. Please run the wizard.

### 0.2.7. Everything works! but live streaming does not - either in ZoneMinder or ZMNinja ####
Check if streaming works in the web interface. If it does not work, zmNinja won't work either. Fix ZM first


## 0.3. I upgraded ZoneMinder to 1.30.2 or above and zmNinja stopped working!

ZoneMinder changed API packaging with ZM 1.30.2 and above. You will have to read your distro notes on how to **properly** update. Read [this](https://forums.zoneminder.com/viewtopic.php?f=36&t=26002&start=30&hilit=api+broken) thread. Before you think zmNinja is the problem, make sure your [APIs are working](https://github.com/pliablepixels/zmNinja/wiki/Validating-if-APIs-work-on-ZM). Summary of reasons why zmNinja might have stopped working:
- You did not check if your APIs are working after the upgrade 
- You did not upgrade properly (just updating the ZM package without following distro instructions with ZM is not sufficient)
- You are missing some key CakePHP modules, likely `php5-apc` which would have been installed if you read all the package instructions. You can install it manually
- You might need to restart your system after upgrading (properly)


## 0.4. I am running ZM on a custom port. zmNinja is unable to reach my ZoneMinder server but I tried on a regular browser (Firefox/Opera/IE) and it I can reach it ####

zmNinja on Android and Desktops uses an embedded chrome browser. Chrome marks certain ports as "unsafe" and won't allow connections to go out. The list of ports to avoid are [here](http://tech-stuff.org/which-ports-are-considered-unsafe-in-browsers/)

## 0.5. The Montage screen is causing issues with my ZM server - I get connection timeout issues or MySQL connection problems ###

* zmNinja uses a different approach to display montage than ZoneMinder. In zmNinja montage screen, I display a snapshot of each monitor and refresh it every few seconds. This results in many short TCP connections constantly being opened and closed. The reason I have to do this is Chrome only allows 6 connections to a domain, which means if I don't keep terminating TCP connections, I won't be able to show more than 6 monitors. Each time I open a new TCP connection for a snapshot, the ZM backend invokes mySQL to authenticate the request. You will need to increase mySQL `max_connections` in `my.cnf` if you are facing time_wait/timeout issues.

## 0.6. Everything works! but event viewing does not work - I see question marks ####
* Look at apache error logs - it often gives you hints
* You don't have php5-gd installed (or php-gd, or libgd). You need this package. For ubuntu it's ``sudo apt-get install php5-gd``. **Make sure you restart apache**.


## 0.7. The app works great - except it doesn't work on ONE Android phone - works in others!

zmNinja uses an embedded chrome browser in its app. If you have safe browsing enabled, it may affect zmNinja. However, if you are facing this problem, its likely you can't access ZM from a mobile web browser either.  The problem that might be occurring is that zmNinja is trying to reach your ZM server and your settings prohibit it from reaching ZM, so it fails. See [this](https://forums.zoneminder.com/viewtopic.php?f=33&t=25946) discussion 

## 0.8. APIs are not working ! ZM console works fine.

Read [this](https://github.com/pliablepixels/zmNinja/wiki/Validating-if-APIs-work-on-ZM)

## 0.9. Everything works when I use LAN IP, but I get "not authenticated" when I use WAN IP

This is likely happening if you use self signed SSL certs.
If you are using self signed certificated, you should make sure the "common name" matches the hostname (or public IP)
of the server you are installing ZM in. If not, zmNinja's SSL handshake will fail.

If you have used 'make-ssl-cert' or a similar tool that automatically generates the cert for you, its very likely
you have certificate that uses the 'unix hostname' of your server. That will not work.

Assuming you are usin apache and have SSL enabled, here is how to regenerate the certs (ubuntu specific, may need to tweak it for your distro)

This will create a self-signed certificate/key pair and store it in /etc/apache2/ssl (you may have to create that directory, or store it elsewhere)

```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/zoneminder.key -out /etc/apache2/ssl/zoneminder.crt
```

Next up, edit your apache ssl config (example /etc/apache2/sites-available/default-ssl.conf)
And add/modify the following lines:

```
SSLCertificateFile /etc/apache2/ssl/zoneminder.crt
SSLCertificateKeyFile /etc/apache2/ssl/zoneminder.key
```

restart apache

```
sudo service apache2 restart
```

## 0.10. I use self signed certificates with SSL and zmNinja auth doesn't work! (works with http) 

**Starting release 1.0.6, you no longer need to install SSL certificates on the phone**. If you are running a version less than 1.0.6 the stuff below applies:

For versions <1.0.6: Please read [the SSL guide] (https://github.com/pliablepixels/zmNinja/blob/master/docs/SSL-Configuration.md). Summary:
* You need to make sure the common name used while generating the cert is the same as the hostname you specify in zmNinja
* You need to make sure you import the SSL cert into your phone (if you are using the mobile app).


## 0.11. I have 20 monitors but zmNinja only shows 10 

Go to developer settings - increase the limit. 

## 0.12. zmNinja montage screen shows all my monitors, but in Event Montage, I only see 5? ##

You are likely using Chrome (Android or desktop version). Chrome allows a total of 6 simultaneous connections to a domain/sub-domain. ZoneMinder uses a long running TCP stream for each monitor display (keeps sending jpeg images). This means you can only display 6 streams at a time in Chrome. I work around this problem by _not_ asking for live streams in montages - I ask for 'snapshots' and keep refreshing snapshots every 2 seconds. This makes montage display non-realtime, but scales to as many monitors you have. In Event Montage however, I am using zms to display long running streams - trying to do snapshots in event montage is a lot of work and I need to keep track of when the event ends, move to next image etc. I limit this to 5 because I need 1 for control messages.  


## 0.13. HTTP Basic Auth is not working 

The login/password fields of zmNinja are not the same as basic auth credentials. These are for ZM's own OPT_AUTH system. To use basic auth, specify the URLs as user:password@server.com/path in the ZM URL, API URL and cgi-bin URL. Also enable authentication and put in any random login/password in the ZM auth fields (x/x)

## 0.14. It doesn't work 

It does. 
If you need more help, please enable Debug Logs (Developer Settings) then please look at the logs and let me know what you see. 

## 0.15. My events list is stale - I don't see the latest events ##

Tap on the "..." menu option and tap refresh. Alternately, exit events view, load another view, and go back to events.


## 0.16. I'm using mocord/record and I don't see events without alarms 

Tap on the "..." menu option and toggle "Show all events". By default, it shows events with at least one alarm frame


## 0.17. Pan/Tilt/Zoom doesn't work

Tilt/Zoom/Presets support has not been added.
But for this to work, PTZ needs to work in ZM first. Once it works in ZM, try it in ZMNinja. 


## 0.18. What is this Event Server 

The Event Server is a contribution I made to ZoneMinder that adds a daemon to the existing list. It listens for new events using shared memory (aka very efficient) and then sends notifications of events to listeners (you can write your own app that listen as well as use zmNinja). This is a chapter on its own, and I have a dedicated page/project for this [here](https://github.com/pliablepixels/zmeventserver). I'd encourage you to install and use it - its very nice.


### 0.18.1. I am using your event server. I get push notifications to my desktop apps, but not my iPhone/Android phone 

Both Apple and Android require that only trusted "servers" can push notifications to your phone. By "trusted", they mean the server needs to use the same SSL certificates that zmNinja uses. That way they can make sure only the author of the app can send the app messages. This makes a lot of sense, because otherwise anyone could spam your phone.

What this means is that you need to enable "usePushProxy" in the event server and have it point to my public push server. If you install the event server, this is enabled by default. If it is not working, check your ZM logs (not ZMNinja) to see if zmeventserver is complaining about anything


### 0.18.2. It looks like you allow me to modify the frequency of push notifications. Very cool - will it send me all events that I missed if I make the frequency of a monitor event push to say, 600 seconds? 

Nope. It only sends the latest events. What it does is before sending push notifications, it checks if the last time a push was sent for this monitor is < the time you specified. If it is, it does not send. That's all.


### 0.18.3. Oooh. I have 20 cameras and I have 15 phones. I've registered push on all of them and I love getting notifications 

Awesome. Happy you liked it. But please help me by configuring zones properly so you don't keep routing a huge number of false alarms to my server. ~~Its running in a VM in an iMac and I'd appreciate you tuning your intervals and zones so my server doesn't die.~~ The push server is now hosted by [www.wk-it.net](www.wk-it.net) - thanks Kevin!

## 0.19. Weird issue. I'm on Android. When I exit the app via the 'back key' or from the menu, I get a "the connection to the server was unsuccessful" error when I start the app again.

See [this](https://github.com/pliablepixels/zmNinja/issues/550#issuecomment-340592978) proposed workaround. I currently have no clue why that is occuring.


## 0.20. Is this free? 

The source code is free, grab it, compile it, use it.
The desktop ports are free as of today. I may charge for it some day.
The mobile ports are in Appstore/Playstore for a fee.


## 0.21. Who are the developers behind this? 

Me.

## 0.22. Is zmNinja an official ZoneMinder product? 

No. But the ZM developers are amazing people who have been very helpful.


## 0.23. I want to donate money 

You could either [donate to  to Zoneminder](https://www.bountysource.com/teams/zoneminder) or [donate to zmNinja](https://salt.bountysource.com/teams/zmninja). Donations to ZoneMinder don't contribute to zmNinja, but the ZoneMinder devs will benefit from it, which is fine too.

## 0.24. I want to donate time/expertise/code 

Great. Make sure you read the [license](https://github.com/pliablepixels/zmNinja/blob/master/LICENSE) , read the [contributing guidelines](https://github.com/pliablepixels/zmNinja/blob/master/CONTRIBUTING.md) and if it works for you, happy to see what you'd like to do.

## 0.25. How to report errors

* I'm not a magician. I don't know why something is not working if you don't provide sufficient inputs. Enable debug logs in zmNinja Developer options and then email me the logs. Thats a good start. 
* Its often hard to infer a problem especially when its due to some unique apache/nginx mungling you might have done but haven't told me about it. In such cases, try and give me remote access to your ZM for a day. Configure a limited user with just one monitor. It will save hours of frustration (mostly on my side). Thanks