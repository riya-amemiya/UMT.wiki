[umt](../wiki/globals) / encodeHex

# Function: encodeHex()

> **encodeHex**(`input`): `string`

Defined in: [Crypto/encodeHex.ts:11](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/Crypto/encodeHex.ts#L11)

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
