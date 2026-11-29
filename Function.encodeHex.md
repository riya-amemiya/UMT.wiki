[umt](../wiki/globals) / encodeHex

# Function: encodeHex()

> **encodeHex**(`input`): `string`

Defined in: [Crypto/encodeHex.ts:21](https://github.com/riya-amemiya/UMT/blob/4a98ccdef4484c71c0a6b49789e55da42f6146e5/package/main/src/Crypto/encodeHex.ts#L21)

Encodes a string or Uint8Array to lowercase hexadecimal

## Parameters

### input

`string` \| `Uint8Array`\<`ArrayBufferLike`\>

The input to encode (strings are UTF-8 encoded first)

## Returns

`string`

Lowercase hexadecimal string with two characters per byte

## Example

```ts
encodeHex("Hello"); // "48656c6c6f"
```
