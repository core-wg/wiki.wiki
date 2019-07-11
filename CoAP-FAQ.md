Collection of questions that tend to come up around CoAP. Answers are provided by various editors, can be conflicting, and do not necessarily reflect any working group consensus.

* Q: How can I do redirects in CoAP?

  A: Protocol-level redirects are considered by some to be a flaw of HTTP, which is not repeated in CoAP. Instead, applications can use links inside the payload:

  * 2.05 Content response with a link-format: The response can provide a link from the requested resource to the "redirection target" using a suitable relation type. That can be `alternate` or `canonical`, for example. This can get a bit tricky when the client uses the Accept option to indicate a different expected format.
  * 2.05 Content response with an application-specific media type: If the application's format already caters for deferring to an actual source.
  * 4.04 Not Found with link-format payload: Should only be used if the link the application followed to this resource was erroneous (but the server still has a good idea of how to help the client). Careful: The error response represents an [anonymous resource](https://tools.ietf.org/html/rfc8288#section-3.2), so relative references can not be used in the payload.

  In any case, it is up to the application to decide whether the it trusts the origin server enough to follow the redirection, and whether the target server can provide suitable credentials for the operation.

* Diagnostic payloads are human readable error messages. Isn't that wasting resources in constrained environments?

* Can I send query parameters in binary form?

* Do I have to send a Uri-Host option?

* Can I send incremental updates over observation?
