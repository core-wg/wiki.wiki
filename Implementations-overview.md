It Would Be Nice To have a list of known CoAP implementations that has details of which features which implementation supports. (The [coap.technology](http://coap.technology/impls.html) list is more of an overview, but we may want to merge those lists at some point in time; [wikipedia](https://en.wikipedia.org/wiki/Constrained_Application_Protocol) has some features listed, but the table won't grow within WP to all the features I'm envisioning).

Properties that implementations can have (some of them, in tabular form, could have sub-features indicated in the same field; some can be N/A rather than missing if they're out of scope for the library's goal (eg. anything transmission-related for a purely message-parsing library)):

* Metadata:
  * Language
  * Minimum [device class](https://tools.ietf.org/html/rfc7228)
* [RFC7252 (CoAP)](https://tools.ietf.org/html/rfc7252):
  * Supports sending requests
  * Supports serving requests
  * Supports CoAP-over-UDP
  * Transmission:
    * Manages reliable transmission (ie. application can mark a package as CON, and at most needs to call a per-context step function repeatedly)
    * Handles ICMP errors (in general? checking the message details?)
    * Handles message deduplication
    * Allows application to tune parameters
      * Can deal with applications setting NSTART > 1
    * Manages message-IDs
  * Request/Response:
    * Can send piggy-backed responses
    * Can send separate responses
    * Sends responses as piggy-backed or separate automatically
    * Allows the application to send separate-NON to CON requests and CON to NON-requests
    * Manages tokens
    * Exposes unknown request options to the server application
      * Automatically produces a "Bad Option" if the server does not handle all critical options
    * Provides an implementation of a cache (may be universal, but it's sufficient if client or server side has one built-in)
    * Provides an implementation of a proxy (all library components being there to build one is sufficient, doesn't need to be a standalone executable)
    * Assists server application authors in producing suitable ETags
    * Lets the client application set a general proxy for all outgoing requests (or on a per-endpoint base)
  * URIs:
    * Implements decompositon of URIs into CoAP options
    * Implements composition of URIs from CoAP options
  * Discovery:
    * Assists the application in providing a .well-known/core resource
      * Builds a .well-known/core for resources made available to the library automatically
    * Assists the application in building requests from discovered services
  * Multicast support (as client, as server)
  * Supports CoAP-over-DTLS (as initiator? as responder?)
    * PSK
    * certificates
    * raw public keys
  * HTTP mapping:
    * Implements a C-H proxy
    * Implements a H-C proxy
    * Provides other assistance for interoperating with HTTP (anything more than having a table of content formats)
* RFC7390 (groupcomm): TBD
* [RFC7641 (observe)](https://tools.ietf.org/html/rfc7641):
  * Supports server side of observations
  * Supports client side of observations
    * Provides access to out-of-sequence notifications
    * Implements active cancellation
  * Supports observations as a proxy
* [RFC7959 (block-wise)](https://tools.ietf.org/html/rfc7959)
  * Implements parsing and serializing a Block option
  * Provides server-side assembly of Block1 messages
  * Provides server-side dissection into Block2 messages
    * Sends a Size2 option
  * Provides client-side dissection into Block1 messages
    * Sends a Size1 option
  * Provides client-side assembly of Block2 messages
  * Provides client-side assembly of multicast requests
  * Allows applications to bypass assembly / dissection to implement random access (server-side, client-side)
* [RFC8613 (OSCORE)](https://tools.ietf.org/html/rfc8613)
  * Implements special handling for OSCORE messages when acting as a proxy ([Section 10](https://tools.ietf.org/html/rfc8613#section-10))
  * Can protect and unprotect OSCORE messages
  * Supported HKDF algorithms
  * Supported AEAD algorithms
  * Supported receive windows
  * Can derive keys and IVs from master credentials
  * Supports Class-I options
  * Splits up or reassembles Proxy-URI options
  * Supports inner-blockwise
  * Assists applications in picking a suitable Request-Tag (if inner-blockwise is not fully supported)
  * Supports observation
  * Supports protected signaling messages
  * Supports using a KID context for namespacing Sender/Recipient IDs
    * Assists the application in sending a KID context on demand
  * Supports OSCORE over HTTP
  * Supports persisting the sender sequence number only periodically ([Appendix B.1.1](https://tools.ietf.org/html/rfc8613#appendix-B.1.1))
  * Supports recovering a lost replay window ([Appendix B.1.2](https://tools.ietf.org/html/rfc8613#appendix-B.1.2))
  * Supports other devices in recovering their lost replay window by answering to Echo requests ([Appendix B.1.2](https://tools.ietf.org/html/rfc8613#appendix-B.1.2))
  * Supports multiply derived security contexts ([Appendix B.2](https://tools.ietf.org/html/rfc8613#appendix-B.2))
* remaining RFCs: TBD

This list will probably grow with differences discovered by the libraries.