The simplest possible Tracker
=============================

In the past, we had people complaining about the size of a library of **30KB** (which is completely ridiculous IMHO), and so to prevent such complains or to give you an overview of the minimun needed to send data to Google Analytics servers, we will describe a step by step here.


The Measurement Protocol
------------------------

As you can see in the [Measurement Protocol Developer Guide](https://developers.google.com/analytics/devguides/collection/protocol/v1/devguide),
to send data to Google Analytics servers you need 3 things:

  - a client ID
  - a well formatted payload
  - an HTTP POST or GET


The Client ID
-------------

As explained in [Required Values For All Hits](https://developers.google.com/analytics/devguides/collection/protocol/v1/reference#required), you need 4 required values each time you send a request, 
all the rest is optional, but if one of those 4 is missing your request will fail.

The **protocol version** is a piece of cake, just use `v=1`.

The **Tracking ID** is quite easy too, you get it from the Google Analytics panel, something following this format `UA-XXXX-Y`.

The **Hit Type** is one of the following strings: `pageview`, `screenview`, `event`, etc. 
(documented here [Hit Type](https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters#t)).