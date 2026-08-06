[umt](../wiki/globals) / trimEndCharacters

# Function: trimEndCharacters()

> **trimEndCharacters**(`string_`, `chars`): `string`

Defined in: [String/trimEndCharacters.ts:14](https://github.com/riya-amemiya/UMT/blob/c84172908b29d2771ffa667140b198476db79508/package/main/src/String/trimEndCharacters.ts#L14)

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
