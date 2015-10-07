How to Build
============

minimum requirements:
- Java
- Ant v1.9.1
- Adobe Flex SDK 4.6

simply run  
`$ ant`

TODO


ActionScript 3.0 Everywhere
---------------------------

This library is somewhat special, I wanted to show that you can port
ActionScript 3.0 source code to more environments than just Flash.

So yeah you can write code that will be compatible between Flash (for the web)
and AIR (for desktop and mobile).

But you can also write code that can be used with another runtime: [Redtamarin](https://github.com/Corsaair/redtamarin).

The Redtamarin project reuse the same ActionScript Virtual Machine (or AVM2)
than the one used inside Flash and AIR, and also allow to produce command-line programs.

In exchange of a slightly more complicated setup, it provide to the developers more options:
being able to track with Google Analytics on the command-line, on the server-side.

Yes it is allowed, in the [Measurement Protocol Overview](https://developers.google.com/analytics/devguides/collection/protocol/v1/?hl=en)
you can read

> Send data from both the client and server.

It would have been a shame to not make it work ;).