[umt](../wiki/globals) / HttpSuccessStatus

# Variable: HttpSuccessStatus

> `const` **HttpSuccessStatus**: `object`

Defined in: [Consts/httpStatus/httpSuccessStatus.ts:7](https://github.com/riya-amemiya/UMT/blob/7c7b3100557e9951715a9653b22d7cdb5b835f23/package/main/src/Consts/httpStatus/httpSuccessStatus.ts#L7)

HTTP 2xx Success Status Codes
Indicates that the client's request was successfully received, understood, and accepted

## Type Declaration

### ACCEPTED

> `readonly` **ACCEPTED**: `202` = `202`

Request has been accepted for processing, but the processing has not been completed

### CREATED

> `readonly` **CREATED**: `201` = `201`

Request has succeeded and a new resource has been created

### NO\_CONTENT

> `readonly` **NO\_CONTENT**: `204` = `204`

Server has fulfilled the request but does not need to return any content

### NON\_AUTHORITATIVE\_INFORMATION

> `readonly` **NON\_AUTHORITATIVE\_INFORMATION**: `203` = `203`

Server returned transformed information from origin server

### OK

> `readonly` **OK**: `200` = `200`

Request has succeeded

### PARTIAL\_CONTENT

> `readonly` **PARTIAL\_CONTENT**: `206` = `206`

Server has fulfilled the partial GET request for the resource

### RESET\_CONTENT

> `readonly` **RESET\_CONTENT**: `205` = `205`

Server has fulfilled the request and the client should reset the document view
