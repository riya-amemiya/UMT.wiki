[umt](../wiki/globals) / decodeBase32ToString

# Function: decodeBase32ToString()

> **decodeBase32ToString**(`input`): `string`

Defined in: [Crypto/decodeBase32ToString.ts:9](https://github.com/riya-amemiya/UMT/blob/a1b5d46465ba67217538ca2c48727b011b0ef1d1/package/main/src/Crypto/decodeBase32ToString.ts#L9)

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
