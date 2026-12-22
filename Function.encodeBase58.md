[umt](../wiki/globals) / encodeBase58

# Function: encodeBase58()

> **encodeBase58**(`input`): `string`

Defined in: [Crypto/encodeBase58.ts:9](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/Crypto/encodeBase58.ts#L9)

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
