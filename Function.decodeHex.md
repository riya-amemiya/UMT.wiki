[umt](../wiki/globals) / decodeHex

# Function: decodeHex()

> **decodeHex**(`input`): `Uint8Array`

Defined in: [Crypto/decodeHex.ts:24](https://github.com/riya-amemiya/UMT/blob/8a1470d567fdc1ee5defe93cb083b52fdce907df/package/main/src/Crypto/decodeHex.ts#L24)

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
