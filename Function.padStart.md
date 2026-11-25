[umt](../wiki/globals) / padStart

# Function: padStart()

> **padStart**(`string_`, `targetLength`, `padString`): `string`

Defined in: [String/padStart.ts:14](https://github.com/riya-amemiya/UMT/blob/2f7f4c78cdf561c1124df03c1131918afbcc1466/package/main/src/String/padStart.ts#L14)

Pads the start of a string with another string until the target length is reached

## Parameters

### string\_

`string`

The original string to pad

### targetLength

`number`

The target length after padding

### padString

`string`

The string to use for padding

## Returns

`string`

The padded string

## Example

```typescript
padStart("123", 5, "0");     // Returns: "00123"
padStart("abc", 8, "def");   // Returns: "defdeabc"
```
