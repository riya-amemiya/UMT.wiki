[umt](../wiki/globals) / encodeBase32

# Function: encodeBase32()

> **encodeBase32**(`input`): `string`

Defined in: [Crypto/encodeBase32.ts:9](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/Crypto/encodeBase32.ts#L9)

Encodes a string or Uint8Array to Base32 format

## Parameters

### input

`string` \| `Uint8Array`\<`ArrayBufferLike`\>

The input to encode

## Returns

`string`

Base32 encoded string

## Example

```ts
encodeBase32("Hello"); // "JBSWY3DP"
```
