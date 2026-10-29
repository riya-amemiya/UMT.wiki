[umt](../wiki/globals) / HttpRedirectionStatus

# Variable: HttpRedirectionStatus

> `const` **HttpRedirectionStatus**: `object`

Defined in: [Consts/httpStatus/httpRedirectionStatus.ts:7](https://github.com/riya-amemiya/UMT/blob/e800ac69e81c59957e3c5bbf109d85bcb4a11544/package/main/src/Consts/httpStatus/httpRedirectionStatus.ts#L7)

HTTP 3xx Redirection Status Codes
Indicates that further action needs to be taken by the user agent in order to fulfill the request

## Type Declaration

### AMBIGUOUS

> `readonly` **AMBIGUOUS**: `300` = `300`

Multiple options for the resource from which the client may choose

### FOUND

> `readonly` **FOUND**: `302` = `302`

Resource temporarily resides under a different URI

### MOVED\_PERMANENTLY

> `readonly` **MOVED\_PERMANENTLY**: `301` = `301`

Resource has been permanently moved to another URI

### NOT\_MODIFIED

> `readonly` **NOT\_MODIFIED**: `304` = `304`

Resource has not been modified since last requested

### PERMANENT\_REDIRECT

> `readonly` **PERMANENT\_REDIRECT**: `308` = `308`

Resource has been permanently moved to another URI, using same HTTP method

### SEE\_OTHER

> `readonly` **SEE\_OTHER**: `303` = `303`

Response to the request can be found under another URI using GET

### TEMPORARY\_REDIRECT

> `readonly` **TEMPORARY\_REDIRECT**: `307` = `307`

Resource temporarily moved to another URI, using same HTTP method
