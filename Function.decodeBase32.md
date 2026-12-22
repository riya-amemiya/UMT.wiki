[umt](../wiki/globals) / decodeBase32

# Function: decodeBase32()

> **decodeBase32**(`input`): `Uint8Array`

Defined in: [Crypto/decodeBase32.ts:18](https://github.com/riya-amemiya/UMT/blob/2a916a624edeb38da41102a19d4923a3be67bfad/package/main/src/Crypto/decodeBase32.ts#L18)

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
