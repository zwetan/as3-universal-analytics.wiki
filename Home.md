Welcome to the **as3-universal-analytics** project.

This is basically Google Universal Analytics for ActionScript 3.0  
we also refer to this project as **uanalytics** for short.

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


Legacy
------

If you absolutely need support for **Flash Player 9.0**  
you can use the library [gaforflash](https://code.google.com/p/gaforflash/), which is now considered legacy (old!).


Non Goals
---------

There is no plan to support a JavaScript Bridge with `analytics.js`.

It is out of question to port the library to ActionScript 2.0 (feel free to fork the project).


Documentation
-------------

[The simplest possible Tracker](SimplestTracker)  
A simple implementation with the essentials explained, if you want to understand how the measurement protocol works.

[Web Property vs App Property](WebVsAppProperty)  
The blurry line between Google Analytics properties.

[Tracking with Flash Player plugin](trackWithFlash)  
For when you want to track from a SWF file.


[Tracking with AIR](trackWithAIR)  
For when you want to track from an AIR application.


[Tracking with Redtamarin](trackWithRedtamarin)  
For when you want to track from the command line.


TODO