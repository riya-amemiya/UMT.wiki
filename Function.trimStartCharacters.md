[umt](../wiki/globals) / trimStartCharacters

# Function: trimStartCharacters()

> **trimStartCharacters**(`string_`, `chars`): `string`

Defined in: [String/trimStartCharacters.ts:14](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/String/trimStartCharacters.ts#L14)

Removes specified characters from the start of a string

## Parameters

### string\_

`string`

The input string to trim

### chars

`string`

Characters to remove from the start

## Returns

`string`

A new string with specified characters removed from the start

## Example

```typescript
trimStartCharacters("!!!hello", "!"); // Returns: "hello"
trimStartCharacters("---123", "-");   // Returns: "123"
trimStartCharacters("abc123", "xyz"); // Returns: "abc123"
```
