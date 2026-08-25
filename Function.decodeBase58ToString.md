[umt](../wiki/globals) / decodeBase58ToString

# Function: decodeBase58ToString()

> **decodeBase58ToString**(`input`): `string`

Defined in: [Crypto/decodeBase58ToString.ts:9](https://github.com/riya-amemiya/UMT/blob/67a45ea18622428b9f304a5e4f1ca78d8ab34786/package/main/src/Crypto/decodeBase58ToString.ts#L9)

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
