[umt](../wiki/globals) / decodeBase64Url

# Function: decodeBase64Url()

> **decodeBase64Url**(`base64UrlString`): `string`

Defined in: [String/decodeBase64Url.ts:10](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/String/decodeBase64Url.ts#L10)

Converts URL-safe Base64 (RFC 4648 section 5) to string

## Parameters

### base64UrlString

`string`

URL-safe Base64 encoded string, with or without "=" padding

## Returns

`string`

Decoded string from URL-safe Base64

## Examples

```ts
decodeBase64Url("SGVsbG8gV29ybGQ"); // "Hello World"
```

```ts
decodeBase64Url("SGVsbG8gV29ybGQ="); // "Hello World"
```
