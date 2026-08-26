[umt](../wiki/globals) / HttpInformationalStatus

# Variable: HttpInformationalStatus

> `const` **HttpInformationalStatus**: `object`

Defined in: [Consts/httpStatus/httpInformationalStatus.ts:8](https://github.com/riya-amemiya/UMT/blob/d04bbb1e9ed67780586a0cc9693c967c3747126d/package/main/src/Consts/httpStatus/httpInformationalStatus.ts#L8)

HTTP 1xx Informational Status Codes
Indicates a provisional response, consisting only of the Status-Line and optional headers,
and is terminated by an empty line

## Type Declaration

### CONTINUE

> `readonly` **CONTINUE**: `100` = `100`

Server has received request headers and client should proceed with request

### EARLYHINTS

> `readonly` **EARLYHINTS**: `103` = `103`

Server is likely to send a final response with the header fields included in the informational response

### PROCESSING

> `readonly` **PROCESSING**: `102` = `102`

Server has received and is processing the request, but no response is available yet

### SWITCHING\_PROTOCOLS

> `readonly` **SWITCHING\_PROTOCOLS**: `101` = `101`

Server is switching protocols according to Upgrade header
