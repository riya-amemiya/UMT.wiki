[umt](../wiki/globals) / HttpServerErrorStatus

# Variable: HttpServerErrorStatus

> `const` **HttpServerErrorStatus**: `object`

Defined in: [Consts/httpStatus/httpServerErrorStatus.ts:7](https://github.com/riya-amemiya/UMT/blob/17098e0ec7a062b060135007e50ff5f21898f100/package/main/src/Consts/httpStatus/httpServerErrorStatus.ts#L7)

HTTP 5xx Server Error Status Codes
Indicates that the server failed to fulfill a valid request

## Type Declaration

### BAD\_GATEWAY

> `readonly` **BAD\_GATEWAY**: `502` = `502`

Server received an invalid response from the upstream server

### GATEWAY\_TIMEOUT

> `readonly` **GATEWAY\_TIMEOUT**: `504` = `504`

Server did not receive a timely response from the upstream server

### HTTP\_VERSION\_NOT\_SUPPORTED

> `readonly` **HTTP\_VERSION\_NOT\_SUPPORTED**: `505` = `505`

Server does not support the HTTP protocol version used in the request

### INTERNAL\_SERVER\_ERROR

> `readonly` **INTERNAL\_SERVER\_ERROR**: `500` = `500`

Server encountered an unexpected condition that prevented it from fulfilling the request

### NOT\_IMPLEMENTED

> `readonly` **NOT\_IMPLEMENTED**: `501` = `501`

Server does not support the functionality required to fulfill the request

### SERVICE\_UNAVAILABLE

> `readonly` **SERVICE\_UNAVAILABLE**: `503` = `503`

Server is temporarily unable to handle the request due to being overloaded or down for maintenance
