[umt](../wiki/globals) / decodeBase32

# Function: decodeBase32()

> **decodeBase32**(`input`): `Uint8Array`

Defined in: [Crypto/decodeBase32.ts:18](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/Crypto/decodeBase32.ts#L18)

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
