Most applications can be built from idempotent handlers (like Resource Directory), or at least with application level mechanisms that make them not require their CoAP stack to perform message deduplication (as [EDHOC does](https://www.ietf.org/archive/id/draft-ietf-lake-edhoc-12.html#name-edhoc-message-deduplication)).

Still, there are cases of requests that can not be altered into idempotent operations without incurring additional round trips. One example is a command "increment volume by some step", as could be sent by a remote control at the press of a button.

To perform message deduplication, a CoAP stack needs to be able to recognize requests and reproduce responses of all non-idempotent operations that happened over the last EXCHANGE_LIFETIME (typically several minutes).
In the general case this requires storing a lot of data: Even at the minimum of data to be stored (say, handlers only produce a single (code, options, payload) variant like (2.04, none, empty), and all clients use incrementing message IDs that compress into a contiguous range), the clients' address still needs to be stored, and that (for the number of clients that can send requests within EXCHANGE_LIFETIME) alone can exceed the available space.

Thus, the server needs to pick a behavior for requests that arrive and can not be stored for deduplication:

* Strict behavior: If the deduplication information can not be stored, the action can not be performed. (5.03 would be a typical response, accompanied by a max-age that indicates when resources are expected to be available again).

  As this creates a service interruption, for services in which the best-effort behavior is unacceptable, SHOULD REALLY consider altering their resources to not require message deduplication.

* Best-effort: If the deduplication information can not be stored, it (or, preferably, some old information) is discarded. This brings the risk of performing an action twice even though deduplication should have prevented it.

Either approach can be aided by these (reducing the cases of service interruption with strict and the cases of potential duplicate action in the best-effort case):

* The server should only store deduplication information for non-idempotent operations.

* The server should limit the information content of responses to non-idempotent operations. It can be minimal (just "this was acted on").

  * *Open question*: Is it acceptable to have different responses to the same request even under deduplication, eg. the "Increase volume" to return the set volume, and that being a higher value to an retransmitted request that is sent later but processed after another party has increased the volume even further? *Probably yes* (at least for some applications) -- then the stored information content would still be minimal. (The request is still performed once, but two results returned, each under the assumption of a different ordering of the request against a concurrent request from another client).

  * *Open question*: How minimal can the request be when it is fallible? For example, if access to the volume is intermittently impossible, the error response might be counted as idempotent (it didn't change any state) and responded to with an error. When a later retransmission arrives, the volume may have become accessible, is changed and the change stored. *Probably that's OK* (again, for some applications), especially if the former is.

* Clients can assist in keeping the state minimal by consistently using No-Response: 26 even in confirmed messages.
  This might save the server implementer the trouble of figuring out the answers to the above questions, as the only response content there can be is "ACK".

* Clients can increment their Message IDs in steps of 1, so that the server can store actions with better compression.

  This is primarily helpful in situations when there is minimal information content in the actions, where it can be expressed using a bit field.
  Once there is more data to the individual actions (typically in the form of response data), that array would quickly become so large that storing the full Message Id can be afforded.

Security considerations:

* Monotonically incrementing numbers fall under the considerations for numeric identifiers (TBD: link relevant documents).

* Consider what happens if a client (maliciously or accidentally) sends what is considered a retransmission on the Message ID layer, but contains different requests. If the server just stores a "I've answered MID X from client Y with the request's successful response", then an attacker (eg. by knowing its Message ID construction and well timed resets) could trick a client into sending some request A, and then some request B to which the server produces a response as if the action had been performed without actually having done it.

  To avoid this, a server may still use information in the request to find the right response, but then needs to store its action history keyed to that information. In the volume example, the "increase volume" and "decrease volume" handlers would each have a list of events (that may well share some memory for compression but not mix semantics), and then could again have the minimal state for each action.

Alternatives considered:

* Prescribing small increments to the client doesn't help much, as the server could still run into an out-of-resources situation with too many clients.
* A strict server that has seen a particular client before (and would like to free up its list of stored responses to the client's previous requests) could send it something like a 4.01 response with an Echo value. However, even after receiving a request it that value echoed does not free the server from its obligation to have responses ready for old requests if they are still in the air. (Given that the server can not rely on the client using the same N_START).

---

This wiki page was inspired by [an erratum reported by Marian Buschsiewege at RFC7252](https://www.rfc-editor.org/errata/eid5429).