[umt](../wiki/globals) / trimEndCharacters

# Function: trimEndCharacters()

> **trimEndCharacters**(`string_`, `chars`): `string`

Defined in: [String/trimEndCharacters.ts:14](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/String/trimEndCharacters.ts#L14)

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
