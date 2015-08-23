The simplest possible Tracker
=============================

In the past, we had people complaining about the size of a library of **30KB** (which is completely ridiculous IMHO), and so to prevent such complains or to give you an overview of the minimun needed to send data to Google Analytics servers, we will describe a step by step here.


The Measurement Protocol
------------------------

As you can see in the [Measurement Protocol Developer Guide](https://developers.google.com/analytics/devguides/collection/protocol/v1/devguide),
to send data to Google Analytics servers you need 3 things:

  - a client ID
  - well formatted payload data
  - an HTTP POST or GET

