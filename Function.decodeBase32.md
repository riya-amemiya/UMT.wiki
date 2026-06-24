[umt](../wiki/globals) / decodeBase32

# Function: decodeBase32()

> **decodeBase32**(`input`): `Uint8Array`

Defined in: [Crypto/decodeBase32.ts:14](https://github.com/riya-amemiya/UMT/blob/11a045e9378b031ef60720d5f775e6fa3181dd3a/package/main/src/Crypto/decodeBase32.ts#L14)

Decodes a Base32 string to Uint8Array

## Parameters

### input

`string`

Base32 encoded string

## Returns

`Uint8Array`

Decoded bytes

## Example

```ts
decodeBase32("JBSWY3DP"); // Uint8Array for "Hello"
```
