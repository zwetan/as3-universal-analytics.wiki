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

Setup
-----

Let's test with a shell script, if you need to be quickly setup use [as3shebang](https://github.com/Corsaair/as3shebang).
```as3
#!/usr/bin/as3shebang -- 

import shell.*;

// this is to dynamically load the precompiled library
var uanalytics:* = Domain.currentDomain.load( "uanalytics.abc" );
trace( uanalytics + " loaded" ); //you should see "uanalytics/0.8 loaded"
```

