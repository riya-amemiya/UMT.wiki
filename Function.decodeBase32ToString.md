[umt](../wiki/globals) / decodeBase32ToString

# Function: decodeBase32ToString()

> **decodeBase32ToString**(`input`): `string`

Defined in: [Crypto/decodeBase32ToString.ts:9](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/Crypto/decodeBase32ToString.ts#L9)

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
