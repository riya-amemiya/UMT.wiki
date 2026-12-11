[umt](../wiki/globals) / decodeBase32

# Function: decodeBase32()

> **decodeBase32**(`input`): `Uint8Array`

Defined in: [Crypto/decodeBase32.ts:23](https://github.com/riya-amemiya/UMT/blob/bbc06fb73080101b3035f21666a90fb1c67561a2/package/main/src/Crypto/decodeBase32.ts#L23)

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
