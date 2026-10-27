[umt](../wiki/globals) / encodeBase58

# Function: encodeBase58()

> **encodeBase58**(`input`): `string`

Defined in: [Crypto/encodeBase58.ts:9](https://github.com/riya-amemiya/UMT/blob/35b2562959c1d55779a272300fe68a62ee48b68d/package/main/src/Crypto/encodeBase58.ts#L9)

Encodes a string or Uint8Array to Base58 format

## Parameters

### input

`string` \| `Uint8Array`\<`ArrayBufferLike`\>

The input to encode

## Returns

`string`

Base58 encoded string

## Example

```ts
encodeBase58("Hello"); // "9Ajdvzr"
```
