[umt](../wiki/globals) / encodeBase58

# Function: encodeBase58()

> **encodeBase58**(`input`): `string`

Defined in: [Crypto/encodeBase58.ts:9](https://github.com/riya-amemiya/UMT/blob/3500b7d69e5096dc1c925d8c5ae6a02d02461057/package/main/src/Crypto/encodeBase58.ts#L9)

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
