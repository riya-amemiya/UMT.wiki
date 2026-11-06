[umt](../wiki/globals) / decodeBase32ToString

# Function: decodeBase32ToString()

> **decodeBase32ToString**(`input`): `string`

Defined in: [Crypto/decodeBase32ToString.ts:9](https://github.com/riya-amemiya/UMT/blob/5afc6511c19902b6a956f2e3cc35b6ed39e5edd4/package/main/src/Crypto/decodeBase32ToString.ts#L9)

Decodes a Base32 string to a UTF-8 string

## Parameters

### input

`string`

Base32 encoded string

## Returns

`string`

Decoded string

## Example

```ts
decodeBase32ToString("JBSWY3DP"); // "Hello"
```
