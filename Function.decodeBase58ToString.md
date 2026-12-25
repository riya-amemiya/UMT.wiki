[umt](../wiki/globals) / decodeBase58ToString

# Function: decodeBase58ToString()

> **decodeBase58ToString**(`input`): `string`

Defined in: [Crypto/decodeBase58ToString.ts:9](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Crypto/decodeBase58ToString.ts#L9)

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
