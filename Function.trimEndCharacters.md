[umt](../wiki/globals) / trimEndCharacters

# Function: trimEndCharacters()

> **trimEndCharacters**(`string_`, `chars`): `string`

Defined in: [String/trimEndCharacters.ts:14](https://github.com/riya-amemiya/UMT/blob/5c3c1c72f017b68d1682f61639cafd77d8f75e2e/package/main/src/String/trimEndCharacters.ts#L14)

Removes specified characters from the end of a string

## Parameters

### string\_

`string`

The input string to trim

### chars

`string`

Characters to remove from the end

## Returns

`string`

A new string with specified characters removed from the end

## Example

```typescript
trimEndCharacters("hello!!!", "!"); // Returns: "hello"
trimEndCharacters("123---", "-");   // Returns: "123"
trimEndCharacters("abc123", "xyz"); // Returns: "abc123"
```
