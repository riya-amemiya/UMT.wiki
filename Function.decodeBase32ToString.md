[umt](../wiki/globals) / decodeBase32ToString

# Function: decodeBase32ToString()

> **decodeBase32ToString**(`input`): `string`

Defined in: [Crypto/decodeBase32ToString.ts:9](https://github.com/riya-amemiya/UMT/blob/7c7b3100557e9951715a9653b22d7cdb5b835f23/package/main/src/Crypto/decodeBase32ToString.ts#L9)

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
