[umt](../wiki/globals) / decodeBase58

# Function: decodeBase58()

> **decodeBase58**(`input`): `Uint8Array`

Defined in: [Crypto/decodeBase58.ts:14](https://github.com/riya-amemiya/UMT/blob/67f4408b8ee095bb98f79c1c44db73b1c823c196/package/main/src/Crypto/decodeBase58.ts#L14)

Decodes a Base58 string to Uint8Array

## Parameters

### input

`string`

Base58 encoded string

## Returns

`Uint8Array`

Decoded bytes

## Example

```ts
decodeBase58("9Ajdvzr"); // Uint8Array for "Hello"
```
