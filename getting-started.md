Getting started with Google Universal Analytics
===============================================
**for ActionScript 3.0** / **Adobe Flash** / **Adobe AIR** / **RedTamarin**  

Account
-------
You need a [Google Analytics account](www.google.com/analytics/) to be able to use the Measurement Protocol.

Inside this account you will be able to create properties,
and for each properties you will obtain a **Tracking ID**.

You can not test / debug / use the Measurement Protocol without such Tracking ID.

The Tracking ID (also known as Web Property ID) use the following format: `UA-XXXX-Y`.


Properties
----------

When you create new property you will have to chose from
- a **Website** Property
- a **Mobile app** Property

In general, if you are hosting a SWF file on a website with a domain name
you will want to use a **Website** Property.

And if you are building an AIR application either for mobile or desktop
you will want to use a **Mobile app** Property.

For Redtamarin programs you can chose
- either a **Website** Property  
  if you want to relay the tracking from the HTML pages  
  to actions made on the behalf of the user server-side
- or a **Mobile app** Property  
  if you want to track a command-line application  
  that interacts with the user

Technically you can send all Hit types ('pageview', 'screenview', 'event', 'transaction', 'item', 'social', 'exception', 'timing') to both the Web and Mobile app properties,
but the reports view will be slightly different.

See [Web Property vs App Property](WebVsAppProperty) for a full comparison.


First Tracking
--------------

You have a property setup, and a Tracking ID `UA-XXXX-Y`, time to send some datas.

[Tracking with Flash Player plugin](trackWithFlash)  
For when you want to track from a SWF file.

[Tracking with AIR](trackWithAIR)  
For when you want to track from an AIR application.

[Tracking with Redtamarin](trackWithRedtamarin)  
For when you want to track from the command line.

Now that you know the basic, it's about what you want to track:
- pages ?
- screens ?
- events ?
- errors ?
- timing ?

We will try to put specialised documentations but you can simply
follow any good documentation, for example [Google Analytics Help](https://support.google.com/analytics).

**Note:**  
Our trackers can track E-Commerce Transaction and Item but it seems
those will be deprecated in favour of Enhanced E-Commerce which uses
more complex parameters that we don't support yet.

In fact, `analytics.js` need to load an additional `ecommerce.js`,
see [Ecommerce Tracking](https://developers.google.com/analytics/devguides/collection/analyticsjs/ecommerce).

We may not support that at all as our focus is on the Measurement Protocol.


Limits and Quotas
-----------------

You simply can not track anything and everything forever, first it would be useless
and second you will hit much faster the hard limits.

It is useless to track everything just for the sake of it or just because you can.

No, you should have a plan, analytics stand for analysing data from past and present
to reveal informations, insights, trends, behaviours, etc.

For example, you may decide to automate the tracking of all your app events like
the `Event.ENTER_FRAME` ... here what gonna happen if you do something
reckless like that:
- you will burn trough your quotas in no-time
- then as per Google policy you will be contacted to use the paid premium options
- and if you don't react you will have your account simply disconnected
- no more free tracking for you

Think about what you want to track and why.

Let's say we have a game, would it not be smarter to track:
- when a player starts a level
- how long he/she spent on this level
- when the level is won or lost
- how many times the user click the help button
- unusual crashes
- etc.

Instead of tracking every single click the player made in the game ?

See those very good examples:  
[Replica Island - Tuning With Metrics Redux](http://replicaisland.blogspot.fr/2010/01/tuning-with-metrics-redux.html)  
[Replica Island - Player Metrics Analysis](http://replicaisland.net/index.php?view=en/player_metrics.php)

Be smart, check [Google Analytics Collection Limits and Quotas](https://developers.google.com/analytics/devguides/collection/protocol/v1/limits-quotas)  
- 10 million hits per month per property
- 200,000 hits per user per day
- 500 hits per session  
  not including ecommerce (item and transaction hit types)

By default our trackers use a `RateLimiter`
- **Online SWF files** (equivalent to *analytics.js*)  
  the `WebTracker` starts with 20 hits  
  that are replenished at a rate of 2 hits per second.
- **AIR applications** (equivalent to *Android SDK*/*iOS SDK*)  
  the `AppTracker` starts with 60 hits  
  that are replenished at a rate of 1 hit every 2 seconds.
- **RedTamarin** (command-line and server-side)  
  the `CliTracker` starts with 100 hits  
  that are replenished at a rate of 10 hits per second.

By default our trackers use a **sample rate** of 100%,
that means all hits are send, but then if your sites or apps
reach millions of users you might consider sampling down
your data to maybe 40% more or less.

By sampling the hits for your site or app, you will still get reliable report
results while staying within the hit limits for your account.

see: [How sampling works](https://support.google.com/analytics/answer/2637192?hl=en)


Tracking is not Spying
----------------------

We can not enforce it but we heavily advise you to follow Google Analytics Policy  
see [Measurement Protocol / SDK / User ID Policy](https://developers.google.com/analytics/devguides/collection/protocol/policy)

most importantly
> You will not upload any data that allows Google to personally identify an individual (such as certain names, Social Security Numbers, email addresses, or any similar data), or data that permanently identifies a particular device (such as a unique device identifier if such an identifier cannot be reset), even in hashed form.

and
> If you upload any data that allows Google to personally identify an individual, your Google Analytics account can be terminated, and you may lose your Google Analytics data.


Useful Links
------------

[Google Analytics Developers](https://developers.google.com/analytics/)

[Google Analytics Help](https://support.google.com/analytics)

[Stack Overflow: google-analytics](http://stackoverflow.com/questions/tagged/google-analytics)

[Measurement Protocol Developer Group](https://groups.google.com/forum/?fromgroups#!forum/google-analytics-measurement-protocol)

[Measurement Protocol Issues Tracker](https://code.google.com/p/analytics-issues/issues/list?q=component=MeasurementProtocol)