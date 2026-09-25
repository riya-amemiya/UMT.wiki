[umt](../wiki/globals) / removePrefix

# Function: removePrefix()

> **removePrefix**(`string_`, `prefix`): `string`

Defined in: [String/removePrefix.ts:12](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/String/removePrefix.ts#L12)

Removes the given prefix from the start of a string once, if present.
Unlike `trimStartCharacters`, which removes any of a set of characters
repeatedly, this removes the exact prefix a single time.

## Parameters

### string\_

`string`

Input string

### prefix

`string`

Prefix to remove

## Returns

`string`

String without the leading prefix

## Example

```ts
removePrefix("https://example.com", "https://"); // "example.com"
removePrefix("example.com", "https://"); // "example.com"
```
