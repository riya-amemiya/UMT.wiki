[umt](../wiki/globals) / encodeBase64Url

# Function: encodeBase64Url()

> **encodeBase64Url**(`char`): `string`

Defined in: [String/encodeBase64Url.ts:10](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/String/encodeBase64Url.ts#L10)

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
