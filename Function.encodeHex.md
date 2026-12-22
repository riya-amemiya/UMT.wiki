[umt](../wiki/globals) / encodeHex

# Function: encodeHex()

> **encodeHex**(`input`): `string`

Defined in: [Crypto/encodeHex.ts:11](https://github.com/riya-amemiya/UMT/blob/9373add8dada5d5cfd8ecb7eadc789a24f8a5817/package/main/src/Crypto/encodeHex.ts#L11)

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
