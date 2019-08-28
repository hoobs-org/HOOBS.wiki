![](https://raw.githubusercontent.com/hoobs-org/HOOBS/master/docs/logo.png)
## Welcome to HOOBS
Pronounced as "huːbz"  

HOOBS a Homebridge stack with a interface that simplifies configuration and installing plugins. This adds a process wrapper for [Homebridge](https://github.com/nfarina/homebridge). It also adds an API that can be used as an endpoint for an application.

[![](https://raw.githubusercontent.com/hoobs-org/HOOBS/master/docs/product-video.gif)](https://vimeo.com/330252973)

HOOBS is not a Homebridge plugin. It is a seperate application designed to be a parent to Homebridge. Since this is independent, it can control Homebridge. This also keeps all of the plugins in one place. No need to install plugins in the global scope, which helps keep your Homebridge server more secure.

## Introduction
HOOBS goal is to make Homebridge more accessible to new inexperienced users and advanced users. To achieve this HOOBS' aim to unify, simplify and make the Homebridge ecosystem more user-friendly.
Starting with a standardized installation in the form of a free downloadable image file that can be easily written to an sdcard. Up to the complete hardware solution which works out of the box.
HOOBS combine hardware and operating system, with server service and user interface for easy installation of your favorite plugins and guide the user with manuals and assistance.

We’re a small team from around the world who are passionate about making the home that you live in a better home – a smart home. That is why we came up with the idea of developing HOOBS which is an out of the box ready to run system for Homebridge. We want to create a solution that even beginners could understand, comfortable with and get a lot of use out of. Our motivation is to serve the homebridge community with a tool that we believe will make their lives easier and we hope our goal will be reached.

## News
Stay up-to-date with the latest HOOBS news.


### FIX URGENT ISSUE V3.0.0 BETA UPGRADE
> Posted: 2019-08-28 by @bobby slope
While upgrading it overwrites the username that looks like a MAC Adress eg:CC:22:3D:E3:CE:31
Please copy this from your old v2.1.1 config to paste it into config of v.3.0.0 beta after upgrade
We are on this now to solve that issue. We keep you updated

### HOOBS 3.0.0 Public Beta Released
> Posted: 2019-08-27 by @bobby slope

Dear Homebridge Community,
We are ready to test the Beta for HOOBS v3 (Homebridge out of the Box Version 3.0.0)
If you want to take part in the beta testing of Version 3.0.0 you can install it or make an upgrade following the instructions here:

### WE STRONGLY RECOMMEND TO MAKE A BACKUP OF YOUR SDCARD AND/OR AT LEAST YOUR CONFIG FILE
### WE GRANT NO WARRANTY THAT YOUR SETUP WORKS PERFECTLY AFTER UPGRADE / MIGRATION - ITS A BETA!

**Using the Upgrade and Migration Utility Plugin:**
Following these instructions: [https://github.com/hoobs-org/HOOBS/wiki/2.3-Upgrading-HOOBS](https://github.com/hoobs-org/HOOBS/wiki/2.3-Upgrading-HOOBS)
**Upgrade or Install Manually (Experts ONLY)**
Following these instructions: [https://github.com/hoobs-org/HOOBS/wiki/2.4-Upgrading-Manually](https://github.com/hoobs-org/HOOBS/wiki/2.4-Upgrading-Manually)

### FIRST BOOT AFTER MIGRATION OR UPGRADE TAKES 3-10 MINUTES TO SETUP NEW VERSION - BE PATIENT

### Enhancements of Version 3.0.0 Beta
HOOBS Setup / Update and Migration Assistant
Plugin for HOOBS v2.1.1 to upgrade to HOOBS Version 3.0.0 Beta
Search for Plugin: Homebridge to Hoobs Migration Utility
https://github.com/hoobs-org/hoobs-upgrade/blob/master/README.md

Upgrade your HOOBS directly with the HOOBS Upgrade Utility for Homebridge
Easy Upgrade from any HOOBS Version (without reflashing SD and no HomeKit reset) v1.0/v1.0/v2.0.0/v2.1.0/v2.1.1
Easy Migration from any existing Homebridge Setup (without reflashing SD and no HomeKit reset)
incl. Plugins and Config

### HOOBS Core
Complete UI redesign, entirely recoded in vueJS and Node
UI Responsive (Mobile / Tablet / Desktop)
Advanced Homebridge controlls: Start, Stop and Restart, Help link, Resetting, Clearing Cache.
Welcome Dashboard incl. Actual Weather information, Weather forecast, Favorite Accessories,
System Health (CPU/RAM/MEMORY) with Detection of Hardware and OS that HOOBS is running on)

### HOOBS Certified Plugins

Search of Certified Plugins / Non Certified Installation also Possible (for the Tinkerers)
Seamless integration of Plugin Installation / Config process without JSON Editing
NPM Namespace @HOOBS/[plugin] for certified Plugins (all Plugins Dev can use this as soon as their Plugin works with HOOBS Automated Config)

### Certified Plugins comes with V3.0.0 Beta
@HOOBS/Wink https://github.com/hoobs-org/homebridge-wink/blob/master/README.md
@HOOBS/Nest https://github.com/hoobs-org/homebridge-nest
@HOOBS/Chamberlain https://github.com/hoobs-org/homebridge-chamberlain/blob/master/README.md
@HOOBS/Google Home https://github.com/hoobs-org/homebridge-google/blob/master/README.md

### Issue Reporting 
Issue Reporting for Beta Testers directly on Github: https://github.com/hoobs-org/HOOBS/issues
Thank you for helping us make the Homebridge experience better, day by day.
Plugin developers,
To get more information on how to get your plugin HOOBS certified, please
contact us via email at plugindev@hoobs.org

Cheers,
Your HOOBS Dev-team

### HOOBS 3.0.0 Beta 5 Released
HOOBS 3.0.0 is now in beta. Beta 5, has a huge install and initilization speed increase. You can try it out, [Install](https://github.com/hoobs-org/HOOBS/wiki/2.5-Installing-from-Scratch) or [Upgrade](https://github.com/hoobs-org/HOOBS/wiki/2.4-Upgrading-Manually).

> Note: This is a beta, and should not be used in a production enviornment. Please backup all configuration files before installing.

### HOOBS 3.0.0 Certified Plugins
> Posted: 2019-08-22 by @mkellsy

HOOBS 3.0.0 now has a store like interface for plugins which allows you to click and browse without searching. This is only done with certified plugins so you don't accidentally install the wrong plugin. You can still search to find any Homebridge plugin.

### HOOBS 3.0.0 Instance Support
> Posted: 2019-08-21 by @mkellsy

HOOBS 3.0.0 can now support multiple instances.

### HOOBS 3.0.0
> Posted: 2019-08-20 by @mkellsy

We started the @hoobs NPM channel. This allows up to vet and certify plugins. Plugins released under the @hoobs will be guaranteed to work, and easier to configure.

### Buy HOOBS in a BOX and get HomeManager APP License for FREE
> Posted: 2019-08-18 by @bobbyslope

Buy HOOBS in a Box on our Website [hoobs.org](https://hoobs.org/product/hoobs-in-a-box/) you will get HomeManager License BASIC or PRO as a **FREE** Gift at Checkout

All information about HomeManager App for iOS on [www.homemanager-app.de](www.homemanager-app.de)

### HOOBS is now fully compatible with HomeManager App (iOS)
> Posted: 2019-08-10 by @bobbyslope

All HOOBS Versions v2.0.0 and newer are fully compatible with the brand-new released configuration app called 
HomeManager for Homebridge

> You can get it [on the Apple Appstore](https://apps.apple.com/app/id1440396849?fbclid=IwAR3EZRHbh3e8Is6B9MZLHlrHIGHAOBZeqTNpYhJycX3j6bk7bAZT5U1x6qo)

**BASIC License** 
* Contains everything to start with homebridge.
* Limitations: Only one server at the same time, max 5 instances.

**PRO License**
* Everything from BASIC.
* No limitations.
* More exclusive features in 2019.

More information about Homemanager App on their website: http://homemanager-app.de

**Available for iOS on Apple Appstore**

Homemanager App is developed and distributed by @rpolenthon

### Version 3.0.0 - Tracking Progress on v3.0.0 Development
> Posted: 2019-08-07 by @bobbyslope

You can now keep track of the Progress on developing HOOBS v.3.0.0 
See milestones for Tracking Progress - [Milestones](https://github.com/hoobs-org/HOOBS/milestones)

### Version 3.0.0 - HOOBS Translation Help needed
> Posted: 2019-08-06 by @bobbyslope

We like to make HOOBS accessible to users as many as possible, therefor we need your help to translate HOOBS into your Language. Thanks for your Support

### Version 3.0.0 - Get all News from HOOBS
> Posted: 2019-08-06 by @bobbyslope

To receive all updates and news  about HOOBS Watch and Star us on GitHub.
 
### Version 3.0.0 - Enhancement preview
> Posted: 2019-08-06 by @bobbyslope

We are proud to announce following enhancements:

**HOOBS Setup / Update and Migration Assistant**
* Setup your HOOBS on Rpi directly from Setupassistant
* Easy Update from any HOOBS Version (without reflashing SD and no HomeKit reset) v1.0/v1.0/v2.0.0/v2.1.0/v2.1.1
* Easy Migration from your existing Homebridge Setup (without reflashing SD and no HomeKit reset)

**HOOBS Core**
* Complete UI redesign, entirely recoded in vueJS and Node
* UI Responsive (Mobile / Tablet / Desktop)
* Advanced Homebridge controlls: Start, Stop and Restart, Help link, Resetting, Clearing Cache.
* Welcome Dashboard 
_incl. Actual Weather information, Time, Sunrise & Sunset, Weather forecast, Favorite Accessories, Service Status Screen, Plugin Status screen._
* Editable Network Connection: Wifi Settings / Ethernet
* Preinstalled Plugins: FFMPEG (omx) / Homebridge-Lib
* Seamless integrated Plugins: homebridge-alexa
* System Health (CPU/RAM/MEMORY) with Detection of Hardware and OS that HOOBS is running on)


**HOOBS Certified Plugins**
* Search of Certified Plugins / Non Certified Installation also Possible (for the Tinkerers)
* Seamless integration of Plugin Installation / Config process without JSON Editing
* NPM Namespace @HOOBS/[plugin] for certified Plugins (all Plugins Dev can use this as soon as their Plugin works with HOOBS Automated Config)

**HOOBS API**
HOOBS API, can be used as an endpoint for an application. HOOBS API uses Express and Node.