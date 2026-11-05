[umt](../wiki/globals) / encodeBase32

# Function: encodeBase32()

> **encodeBase32**(`input`): `string`

Defined in: [Crypto/encodeBase32.ts:9](https://github.com/riya-amemiya/UMT/blob/765f4bd7831470d816c3988a7d8c267ad1c3fde6/package/main/src/Crypto/encodeBase32.ts#L9)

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
