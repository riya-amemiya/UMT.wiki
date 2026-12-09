[umt](../wiki/globals) / HttpStatus

# Variable: HttpStatus

> `const` **HttpStatus**: `object`

Defined in: [Consts/httpStatus/index.ts:8](https://github.com/riya-amemiya/UMT/blob/73fecef22d2d2625026cc19f857764610ffc138a/package/main/src/Consts/httpStatus/index.ts#L8)

## Type Declaration

### ACCEPTED

> `readonly` **ACCEPTED**: `202` = `202`

Request has been accepted for processing, but the processing has not been completed

### AMBIGUOUS

> `readonly` **AMBIGUOUS**: `300` = `300`

Multiple options for the resource from which the client may choose

### BAD\_GATEWAY

> `readonly` **BAD\_GATEWAY**: `502` = `502`

Server received an invalid response from the upstream server

### BAD\_REQUEST

> `readonly` **BAD\_REQUEST**: `400` = `400`

Server cannot or will not process the request due to a client error

### CONFLICT

> `readonly` **CONFLICT**: `409` = `409`

Request conflicts with the current state of the server

### CONTINUE

> `readonly` **CONTINUE**: `100` = `100`

Server has received request headers and client should proceed with request

### CREATED

> `readonly` **CREATED**: `201` = `201`

Request has succeeded and a new resource has been created

### EARLYHINTS

> `readonly` **EARLYHINTS**: `103` = `103`

Server is likely to send a final response with the header fields included in the informational response

### EXPECTATION\_FAILED

> `readonly` **EXPECTATION\_FAILED**: `417` = `417`

Expectation indicated by the Expect request header field cannot be met

### FAILED\_DEPENDENCY

> `readonly` **FAILED\_DEPENDENCY**: `424` = `424`

Request failed due to failure of a previous request

### FORBIDDEN

> `readonly` **FORBIDDEN**: `403` = `403`

Server understood the request but refuses to authorize it

### FOUND

> `readonly` **FOUND**: `302` = `302`

Resource temporarily resides under a different URI

### GATEWAY\_TIMEOUT

> `readonly` **GATEWAY\_TIMEOUT**: `504` = `504`

Server did not receive a timely response from the upstream server

### GONE

> `readonly` **GONE**: `410` = `410`

Resource requested is no longer available and will not be available again

### HTTP\_VERSION\_NOT\_SUPPORTED

> `readonly` **HTTP\_VERSION\_NOT\_SUPPORTED**: `505` = `505`

Server does not support the HTTP protocol version used in the request

### I\_AM\_A\_TEAPOT

> `readonly` **I\_AM\_A\_TEAPOT**: `418` = `418`

Server refuses to brew coffee because it is a teapot (April Fools' joke)

### INTERNAL\_SERVER\_ERROR

> `readonly` **INTERNAL\_SERVER\_ERROR**: `500` = `500`

Server encountered an unexpected condition that prevented it from fulfilling the request

### LENGTH\_REQUIRED

> `readonly` **LENGTH\_REQUIRED**: `411` = `411`

Server requires request to have Content-Length header

### METHOD\_NOT\_ALLOWED

> `readonly` **METHOD\_NOT\_ALLOWED**: `405` = `405`

Method specified in the request is not allowed for the resource

### MISDIRECTED

> `readonly` **MISDIRECTED**: `421` = `421`

Request was directed at a server that is not able to produce a response

### MOVED\_PERMANENTLY

> `readonly` **MOVED\_PERMANENTLY**: `301` = `301`

Resource has been permanently moved to another URI

### NO\_CONTENT

> `readonly` **NO\_CONTENT**: `204` = `204`

Server has fulfilled the request but does not need to return any content

### NON\_AUTHORITATIVE\_INFORMATION

> `readonly` **NON\_AUTHORITATIVE\_INFORMATION**: `203` = `203`

Server returned transformed information from origin server

### NOT\_ACCEPTABLE

> `readonly` **NOT\_ACCEPTABLE**: `406` = `406`

Resource cannot generate content according to the Accept headers

### NOT\_FOUND

> `readonly` **NOT\_FOUND**: `404` = `404`

Server cannot find the requested resource

### NOT\_IMPLEMENTED

> `readonly` **NOT\_IMPLEMENTED**: `501` = `501`

Server does not support the functionality required to fulfill the request

### NOT\_MODIFIED

> `readonly` **NOT\_MODIFIED**: `304` = `304`

Resource has not been modified since last requested

### OK

> `readonly` **OK**: `200` = `200`

Request has succeeded

### PARTIAL\_CONTENT

> `readonly` **PARTIAL\_CONTENT**: `206` = `206`

Server has fulfilled the partial GET request for the resource

### PAYLOAD\_TOO\_LARGE

> `readonly` **PAYLOAD\_TOO\_LARGE**: `413` = `413`

Request entity is larger than limits defined by server

### PAYMENT\_REQUIRED

> `readonly` **PAYMENT\_REQUIRED**: `402` = `402`

Payment is required for access to the resource

### PERMANENT\_REDIRECT

> `readonly` **PERMANENT\_REDIRECT**: `308` = `308`

Resource has been permanently moved to another URI, using same HTTP method

### PRECONDITION\_FAILED

> `readonly` **PRECONDITION\_FAILED**: `412` = `412`

Server does not meet one of the preconditions specified in request headers

### PRECONDITION\_REQUIRED

> `readonly` **PRECONDITION\_REQUIRED**: `428` = `428`

Origin server requires the request to be conditional

### PROCESSING

> `readonly` **PROCESSING**: `102` = `102`

Server has received and is processing the request, but no response is available yet

### PROXY\_AUTHENTICATION\_REQUIRED

> `readonly` **PROXY\_AUTHENTICATION\_REQUIRED**: `407` = `407`

Client must first authenticate itself with the proxy

### REQUEST\_TIMEOUT

> `readonly` **REQUEST\_TIMEOUT**: `408` = `408`

Server timed out waiting for the request

### REQUESTED\_RANGE\_NOT\_SATISFIABLE

> `readonly` **REQUESTED\_RANGE\_NOT\_SATISFIABLE**: `416` = `416`

Range specified by the Range header field cannot be fulfilled

### RESET\_CONTENT

> `readonly` **RESET\_CONTENT**: `205` = `205`

Server has fulfilled the request and the client should reset the document view

### SEE\_OTHER

> `readonly` **SEE\_OTHER**: `303` = `303`

Response to the request can be found under another URI using GET

### SERVICE\_UNAVAILABLE

> `readonly` **SERVICE\_UNAVAILABLE**: `503` = `503`

Server is temporarily unable to handle the request due to being overloaded or down for maintenance

### SWITCHING\_PROTOCOLS

> `readonly` **SWITCHING\_PROTOCOLS**: `101` = `101`

Server is switching protocols according to Upgrade header

### TEMPORARY\_REDIRECT

> `readonly` **TEMPORARY\_REDIRECT**: `307` = `307`

Resource temporarily moved to another URI, using same HTTP method

### TOO\_MANY\_REQUESTS

> `readonly` **TOO\_MANY\_REQUESTS**: `429` = `429`

User has sent too many requests in a given amount of time

### UNAUTHORIZED

> `readonly` **UNAUTHORIZED**: `401` = `401`

Request requires user authentication

### UNPROCESSABLE\_ENTITY

> `readonly` **UNPROCESSABLE\_ENTITY**: `422` = `422`

Request was well-formed but unable to be followed due to semantic errors

### UNSUPPORTED\_MEDIA\_TYPE

> `readonly` **UNSUPPORTED\_MEDIA\_TYPE**: `415` = `415`

Media format of the requested data is not supported by the server

### URI\_TOO\_LONG

> `readonly` **URI\_TOO\_LONG**: `414` = `414`

URI requested by the client is longer than the server is willing to interpret
