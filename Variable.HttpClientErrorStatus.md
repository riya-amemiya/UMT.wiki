[umt](../wiki/globals) / HttpClientErrorStatus

# Variable: HttpClientErrorStatus

> `const` **HttpClientErrorStatus**: `object`

Defined in: [Consts/httpStatus/httpClientErrorStatus.ts:7](https://github.com/riya-amemiya/UMT/blob/96b1ea6ed35f4fdd0e954671128bebf09f3db2a4/package/main/src/Consts/httpStatus/httpClientErrorStatus.ts#L7)

HTTP 4xx Client Error Status Codes
Indicates that the client seems to have made an error in the request

## Type Declaration

### BAD\_REQUEST

> `readonly` **BAD\_REQUEST**: `400` = `400`

Server cannot or will not process the request due to a client error

### CONFLICT

> `readonly` **CONFLICT**: `409` = `409`

Request conflicts with the current state of the server

### EXPECTATION\_FAILED

> `readonly` **EXPECTATION\_FAILED**: `417` = `417`

Expectation indicated by the Expect request header field cannot be met

### FAILED\_DEPENDENCY

> `readonly` **FAILED\_DEPENDENCY**: `424` = `424`

Request failed due to failure of a previous request

### FORBIDDEN

> `readonly` **FORBIDDEN**: `403` = `403`

Server understood the request but refuses to authorize it

### GONE

> `readonly` **GONE**: `410` = `410`

Resource requested is no longer available and will not be available again

### I\_AM\_A\_TEAPOT

> `readonly` **I\_AM\_A\_TEAPOT**: `418` = `418`

Server refuses to brew coffee because it is a teapot (April Fools' joke)

### LENGTH\_REQUIRED

> `readonly` **LENGTH\_REQUIRED**: `411` = `411`

Server requires request to have Content-Length header

### METHOD\_NOT\_ALLOWED

> `readonly` **METHOD\_NOT\_ALLOWED**: `405` = `405`

Method specified in the request is not allowed for the resource

### MISDIRECTED

> `readonly` **MISDIRECTED**: `421` = `421`

Request was directed at a server that is not able to produce a response

### NOT\_ACCEPTABLE

> `readonly` **NOT\_ACCEPTABLE**: `406` = `406`

Resource cannot generate content according to the Accept headers

### NOT\_FOUND

> `readonly` **NOT\_FOUND**: `404` = `404`

Server cannot find the requested resource

### PAYLOAD\_TOO\_LARGE

> `readonly` **PAYLOAD\_TOO\_LARGE**: `413` = `413`

Request entity is larger than limits defined by server

### PAYMENT\_REQUIRED

> `readonly` **PAYMENT\_REQUIRED**: `402` = `402`

Payment is required for access to the resource

### PRECONDITION\_FAILED

> `readonly` **PRECONDITION\_FAILED**: `412` = `412`

Server does not meet one of the preconditions specified in request headers

### PRECONDITION\_REQUIRED

> `readonly` **PRECONDITION\_REQUIRED**: `428` = `428`

Origin server requires the request to be conditional

### PROXY\_AUTHENTICATION\_REQUIRED

> `readonly` **PROXY\_AUTHENTICATION\_REQUIRED**: `407` = `407`

Client must first authenticate itself with the proxy

### REQUEST\_TIMEOUT

> `readonly` **REQUEST\_TIMEOUT**: `408` = `408`

Server timed out waiting for the request

### REQUESTED\_RANGE\_NOT\_SATISFIABLE

> `readonly` **REQUESTED\_RANGE\_NOT\_SATISFIABLE**: `416` = `416`

Range specified by the Range header field cannot be fulfilled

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
