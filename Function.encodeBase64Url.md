[umt](../wiki/globals) / encodeBase64Url

# Function: encodeBase64Url()

> **encodeBase64Url**(`char`): `string`

Defined in: [String/encodeBase64Url.ts:10](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/String/encodeBase64Url.ts#L10)

Convert string to URL-safe Base64 (RFC 4648 section 5) without padding

## Parameters

### char

`string`

String to convert to URL-safe Base64

## Returns

`string`

URL-safe Base64 encoded string using "-" and "_" and no "=" padding

## Examples

```ts
encodeBase64Url("Hello World"); // "SGVsbG8gV29ybGQ"
```

```ts
encodeBase64Url("???>"); // "Pz8_Pg"
```
