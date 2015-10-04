Welcome to the **as3-universal-analytics** project.

This is basically Google Universal Analytics for ActionScript 3.0  
we also refer to this project as **uanalytics** for short.

The current and latest version is **uanalytics v0.8**  
you can [download it here](https://github.com/zwetan/as3-universal-analytics/releases)


Documentation
-------------

Each release contains the source code HTML documentation with examples and usages.

[Getting started with Google Universal Analytics](getting-started)  
Some intro here.

[The simplest possible Tracker](SimplestTracker)  
A simple implementation with the essentials explained,  
if you want to understand how the measurement protocol works.

[Web Property vs App Property](WebVsAppProperty)  
The blurry line between Google Analytics properties.

[Tracking with Flash Player plugin](trackWithFlash)  
For when you want to track from a SWF file.


[Tracking with AIR](trackWithAIR)  
For when you want to track from an AIR application.


[Tracking with Redtamarin](trackWithRedtamarin)  
For when you want to track from the command line.


TODO


Minimum Requirement
-------------------

This library require **Flash Player 11.0**  and/or **AIR 3.0**  
(both released on 04/10/2011).

This library can also work on the command line and server side  
with [RedTamarin](https://github.com/Corsaair/redtamarin) and/or [as3shebang](https://github.com/Corsaair/as3shebang)  
(both released on 25/10/2014).

It is possible to backport the library for earlier versions (FP 10.0 and AIR 2.0),  
you will need to provide your own implementation of  
`libraries.uanalytics.utils.generateUUID()`.

It is even possible to backport the library for much earlier versions (FP 9.0 and AIR 1.0),  
you will need to rewrite the code without using the `Vector` class.


Legacy
------

If you absolutely need support for **Flash Player 9.0**  
you can use the library [gaforflash](https://code.google.com/p/gaforflash/), which is now considered legacy (old!).


Non Goals
---------

There is no plan to support a JavaScript Bridge with `analytics.js`.

It is out of question to port the library to ActionScript 2.0 (feel free to fork the project).


Support
-------

Not only I have a spent some time writing the code, I have also put quite some time writing the documentation, please do read the [documentation](#documentation) first.

If you still encounter problems, and/or things do not work  
please do not send me direct email or direct twitter/google+/facebook messages  
[Create a new issue](https://github.com/zwetan/as3-universal-analytics/issues/new) instead.

Misc.
-----

If you like this analytic library and want to show your appreciation  
please star this Github project, and mucho thanks for that.


don't be an a\*\*hole
---------------------

test