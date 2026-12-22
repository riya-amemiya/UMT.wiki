[umt](../wiki/globals) / decodeHex

# Function: decodeHex()

> **decodeHex**(`input`): `Uint8Array`

Defined in: [Crypto/decodeHex.ts:24](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Crypto/decodeHex.ts#L24)

Decodes a hexadecimal string to Uint8Array

## Parameters

### input

`string`

Hexadecimal string (lowercase or uppercase, two characters per byte)

## Returns

`Uint8Array`

Decoded bytes

## Example

```ts
decodeHex("48656c6c6f"); // Uint8Array for "Hello"
```
