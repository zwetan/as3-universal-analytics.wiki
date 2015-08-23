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

So, the real hard parameter to manage is the **Client ID** 
(again documented here [Client ID](https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters#cid)).

The problem is not really to generate that client ID but to save it and reuse it.

If for example you generate a new Client ID for each requests, 
the Google Analytics servers will see a different user for each request, 
something you really don't want.

Another example would be tracking the same user from 2 different environments: 
on a web page the user would be tracked by `analytics.js` 
and within that page a SWF file using `analytics.swc` would track also that user.

In that case, if you use 2 different Client ID, you can not follow the flow of the user browsing.

At the opposite, if you re-use the same Client ID, you can see where and when the user navigate from the HTML to the SWF (for example) etc.

If in an HTML environment you would use `Cookies`, 
in a Flash environment we advise you to use the `SharedObject` class
```as3
var so:SharedObject = SharedObject.getLocal( "_ga" );
var cid:String;

if( !_so.data.clientid )
{
    cid = generateUUID(); //not found so we generate it
    so.data.clientid = cid;   //then we save it
    so.flush( 1024 );
}
else
{
    cid = so.data.clientid; //found so we reuse it
}
```

For the Client ID generation, the best method we know of is the implementation you can find here 
`google.analytics.utils.generateUUID()`.

Why best ?

  - it reuses [flash.crypto.generateRandomBytes](http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/crypto/package.html#generateRandomBytes()), eg. "The random sequence is generated using cryptographically strong functions provided by the operating system."
  - it generates a valid [UUID v4](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_.28random.29)
  - it follow to the letter the [Measurement Protocol Client ID](https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters#cid) documentation, eg. "The value of this field should be a random UUID (version 4) as described in [http://www.ietf.org/rfc/rfc4122.txt](http://www.ietf.org/rfc/rfc4122.txt)"

That said, you could use different way to generate this Client ID.

Basically, it just need to be a random sequence to anonymously identify a particular user, device or browser instance, we could then reuse what we were doing for **gaforflash**:
```as3
function generate32bitRandom():int
{
    return Math.round( Math.random() * 0x7fffffff );
}

function generateHash( input:String ):int
{
    var hash:int      = 1;
    var leftMost7:int = 0;
    var pos:int;
    var current:int;
    
    if(input != null && input != "")
    {
        hash = 0;
        
        for( pos = input.length - 1 ; pos >= 0 ; pos-- )
        {
            current   = input.charCodeAt(pos);
            hash      = ((hash << 6) & 0xfffffff) + current + (current << 14);
            leftMost7 = hash & 0xfe00000;
            
            if(leftMost7 != 0)
            {
                hash ^= leftMost7 >> 21;
            }
        }
    }
    
    return hash;
}

function generateUserDataHash():Number
{
    var data:String = "";
        data += Capabilities.cpuArchitecture;
        data += Capabilities.language;
        data += Capabilities.manufacturer;
        data += Capabilities.os;
        data += Capabilities.screenColor;
        data += Capabilities.screenDPI;
        data += Capabilities.screenResolutionX + "x" + Capabilities.screenResolutionY;

    return generateHash( data );
}

function getClientID():Number
{
    var cid:Number = (generate32bitRandom() ^ generateUserDataHash()) * 0x7fffffff;
    return cid;
}
```


Well Formatted Payload Data
---------------------------

It is all about following the rules of the [Measurement Protocol Parameter Reference](https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters) but most importantly how to encode them correctly.

It is described here [URL Encoding Values](https://developers.google.com/analytics/devguides/collection/protocol/v1/reference#encoding) with the following
> All values sent to Google Analytics must be both UTF-8 and [URL Encoded](http://en.wikipedia.org/wiki/Percent-encoding).  
> To send the key `dp` with the value `/my page €`, you will first need to make sure this is UTF-8 encoded, then url encoded, resulting in the final string:  
> `dp=%2Fmy%20page%20%E2%82%AC`  
> If any of the characters are encoded incorrectly, they will be replaced with the unicode replacement character `xFFFD`.

And then come ECMAScript history and ActionScript 3.0 ...

In AS3 you have basically 3 different way to URL Encode stuff

  - the [escape()](http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/package.html#escape()) function  
    Converts the parameter to a string and encodes it in a URL-encoded format, where most nonalphanumeric characters are replaced with `%` hexadecimal sequences. 
  - the [encodeURI()](http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/package.html#encodeURI()) function  
    Encodes a string into a valid URI (Uniform Resource Identifier).  
    Converts a complete URI into a string in which all characters are encoded as UTF-8 escape sequences unless a character belongs to a small group of basic characters.
  - the [encodeURIComponent()](http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/package.html#encodeURIComponent()) function  
    Encodes a string into a valid URI component.  
    Converts a substring of a URI into a string in which all characters are encoded as UTF-8 escape sequences unless a character belongs to a very small group of basic characters.

and the nuance between them is subtle ...

To keep a long story short, you really need to follow [RFC 2396](http://www.ietf.org/rfc/rfc2396.txt), read a bit O'Reilly's "HTML: The Definitive Guide" (page 164), and then you understand you need to use `encodeURIComponent()`.

For example, you would do that
```as3
var payload:String = "";
    payload += "dp=" + encodeURIComponent( "/my page €" );
```

A longer example would be
```as3
var trackingID:String = "UA-123456-0";
var clientID:String   = generateUUID();

var payload:Array = [];
    payload.push( "v=1" );
    payload.push( "tid=" + trackingID );
    payload.push( "cid=" + clientID );
    payload.push( "t=pageview" );
    payload.push( "dh=mydomain.com" );
    payload.push( "dp=" + encodeURIComponent( "/my page €" ) );
    payload.push( "dt=" + encodeURIComponent( "My Page Title with €" ) );

var data:String = payload.join( "&" );
```


An HTTP POST or GET
-------------------

TODO