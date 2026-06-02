[umt](../wiki/globals) / decodeBase58ToString

# Function: decodeBase58ToString()

> **decodeBase58ToString**(`input`): `string`

Defined in: [Crypto/decodeBase58ToString.ts:9](https://github.com/riya-amemiya/UMT/blob/1eaec0f1091c10d041baeb72b9dd83ee75831c8e/package/main/src/Crypto/decodeBase58ToString.ts#L9)

Decodes a Base58 string to a UTF-8 string

## Parameters

### input

`string`

Base58 encoded string

## Returns

`string`

Decoded string

## Example

```ts
decodeBase58ToString("9Ajdvzr"); // "Hello"
```
