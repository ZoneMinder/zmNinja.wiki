In order to provide the highest levels of security while working around software limitations with project frameworks, a few steps are required.  This guide will provide a reference for establishing all common security mechanisms to operate with zmNinja.

# Overview

This guide will set up the following: 
1. Redirect HTTP to HTTPS.
1. Set up a proxy to use HTTPS encryption and convert basicauth Query String tokens from zmNinja into actionable Basic Authentication.
1. Set up a proxy to enable Basic Auth with zmNinja.
1. Set up hosts file to redirect the locally.
1. Enable zmNinja to connect.

This guide expects you have 
* Apache set up and running ([apt, yum, snap, pacman, emerge, port] install apache2) on your proxy server
* an externally accessible server, which will be referred to as MYEXTERNALSERVERDOTCOM
* an email address, referred to as MYEMAIL
* The IP address of your zoneminder as accessed by your proxy, referred to as LOCALZONEMINDERIPADDRESS
* Your desired username and password refered to as USERNAME and PASSWORD respectively

# Setting up an Apache Proxy / Reverse Proxy

The basic flow is as follows
1. App/User connects to HTTP server and is redirected to HTTPS.
1. App/User connects to HTTPS server with encryption and the zmNinja Query String value "basicauth" is converted from a query string into a Basic Authentication header
1. The, now properly formatted, Basic Authentication request is forwarded to the Basic Authentication V-Host.  This is required because the request has already begun processing and the request cannot be modified before processing.
1. The Basic Authentication check occurs and the request is forwarded to ZoneMinder, or rejected.


## Password File
To set up a password file with apache, utilize the following command as root
`export HISTCONTROL=ignorespace
 htpasswd -c /etc/apache2/passwd-nospecial "USERNAME" "PASSWORD"`

## HTTPS to AUTH server redirect
In order to allow the HTTPS 

##
The typical method of setting up an Apache Virtual Host Server is to place one Virtual Host per file so that you can enable/disable the v-hosts individually.  I am separating these here as such.  However, a more practical solution will be to copy all VirtualHosts into a single file.  

### 


