[umt](../wiki/globals) / trimEndCharacters

# Function: trimEndCharacters()

> **trimEndCharacters**(`string_`, `chars`): `string`

Defined in: [String/trimEndCharacters.ts:14](https://github.com/riya-amemiya/UMT/blob/cb8f66cd65eec3e907d2e1df26a79a76ed9c5e5b/package/main/src/String/trimEndCharacters.ts#L14)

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
