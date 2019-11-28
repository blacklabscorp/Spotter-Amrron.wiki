Welcome to the Spotter-Amrron wiki!

Disclaimer:
This is a beginning programming project so learning to build through Python is my primary goal and supporting efforts of a great emergency radio network effort;  It is open source for your development and improve upon the coded modules to forward the design to it's targets.  While it's open source for you to take and do as you see fit, I am restricting contribution to Amrron Corp members.  If your interested in contributing please key exchange me at the following email: romeo_07@unseen.is

* v1.0 Base station target implementation
* v2.0 Remote collection station
* v3.0 IOT collection and plotting of reported events

**Initial Module upload**
Initial upload had an errant default file with keys in it, this has since been pulled and _copy dummy files without variables was checked in.  Key file was already separated as these have the API keys to protect, they will be moved into env variables alternatively.  Thanks to my Alpha testers for that lesson of checking for errant files before check-in.

1. Twilio feature ready for one way broadcast to SMS & Phone this is functional.  You will need to secure your own Authentication and password keys for this service to use this feature.  Since this is effectively a spamming service it is very attractive to spammers to steal your account I am happy to share the lessons learned on this in a seperate post but make sure to setup the following:
* Keys in Env Variables, not config files
* Two factor authentication turned on to the console site
* careful of public GitHub it is scripted by hackers to look for keys, especially to Twilio.
* Geo restrict API usage for both SMS and Phone to prevent international usage of the API if your compromised
* Turn off Auto renew which is a default to minimize impact
* Check alerts daily for errors and suspicious activity.

2. Google Geocode for Zip to Coordinates mapping retrieving is functional
3. Sunspot XML weather data retrieving, working on storing

