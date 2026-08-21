[umt](../wiki/globals) / encodeBase32

# Function: encodeBase32()

> **encodeBase32**(`input`): `string`

Defined in: [Crypto/encodeBase32.ts:9](https://github.com/riya-amemiya/UMT/blob/2cb22a238a6a468880012f92ba124a3f935f36e7/package/main/src/Crypto/encodeBase32.ts#L9)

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
