[umt](../wiki/globals) / decodeBase58ToString

# Function: decodeBase58ToString()

> **decodeBase58ToString**(`input`): `string`

Defined in: [Crypto/decodeBase58ToString.ts:9](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/Crypto/decodeBase58ToString.ts#L9)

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
