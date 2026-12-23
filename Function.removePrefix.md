[umt](../wiki/globals) / removePrefix

# Function: removePrefix()

> **removePrefix**(`string_`, `prefix`): `string`

Defined in: [String/removePrefix.ts:12](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/String/removePrefix.ts#L12)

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
