[umt](../wiki/globals) / trimStartCharacters

# Function: trimStartCharacters()

> **trimStartCharacters**(`string_`, `chars`): `string`

Defined in: [String/trimStartCharacters.ts:14](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/String/trimStartCharacters.ts#L14)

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
