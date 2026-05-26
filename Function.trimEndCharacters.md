[umt](../wiki/globals) / trimEndCharacters

# Function: trimEndCharacters()

> **trimEndCharacters**(`string_`, `chars`): `string`

Defined in: [String/trimEndCharacters.ts:14](https://github.com/riya-amemiya/UMT/blob/98c94577ded278a7d31379e1d80499b366b4a8e4/package/main/src/String/trimEndCharacters.ts#L14)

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
