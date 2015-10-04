Tracking with Redtamarin
========================

For when you want to track from the command line.

**Use Cases**
  - command-line tools and server-side programs
  - ~~to track Windows command-line executables~~ (not supported yet)
  - to track Mac OS X command-line executables
  - to track Linux command-line executables
  - to track Mac OS X shell scripts
  - to track Linux shell scripts
  - to track from ActionScript 3.0 server side  
    from CGI, REST API, AMF calls, etc.

**Limitations**
  - the domain will default to `localhost`
  - `https://` connections over SSL are not fully supported yet  
    you will need to use the `CurlHitSender` instead of the default `BSDSocketHitSender`
  - maybe some issues with firewall

**Optionals**
  - queue hit requests when there is no Internet connection

Basic Setup
-----------

Let's test with a shell script, if you need to be quickly setup use [as3shebang](https://github.com/Corsaair/as3shebang).
```as3
#!/usr/bin/as3shebang -- 

import shell.*;

// this is to dynamically load the precompiled library
var uanalytics:* = Domain.currentDomain.load( "uanalytics.abc" );
trace( uanalytics + " loaded" ); //you should see "uanalytics/0.8 loaded"

//now you can import uanalytics related classes
import libraries.uanalytics.tracker.*;

//replace with a valid Tracking ID
var trackingID:String = "UA-12345-67"; //we use Web Property

// in a shell script the typing is lose
// and var tracker:CliTracker would create a bug
var tracker = new CliTracker( trackingID ); //hey no type like JS
trace( "trackingId = " + tracker.trackingId );
trace( "  clientId = " + tracker.clientId );

// let's send a pageview
var sent:Boolean = tracker.pageview( "/hello/world", "Hello World" );
trace( "sent = " + sent );
```

Open your Real-Time reports on the Web Property and run the script  
`$ ./test_analytics1`

You should see the following output:  
```bash
uanalytics 0.8.0 loaded
trackingId = UA-12345-67
  clientId = 5e8a9e20-28c6-4de2-8d62-545ec9b94f2c
sent = true
```
