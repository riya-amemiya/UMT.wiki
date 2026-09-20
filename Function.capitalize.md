[umt](../wiki/globals) / capitalize

# Function: capitalize()

> **capitalize**(`string_`): `string`

Defined in: [String/capitalize.ts:12](https://github.com/riya-amemiya/UMT/blob/31aa620280fdf5ef575f659a1d2e6faa8d3cc914/package/main/src/String/capitalize.ts#L12)

Capitalizes the first grapheme of a string. Surrogate-pair safe.
Does not lowercase the rest of the string.

## Parameters

### string\_

`string`

Input string

## Returns

`string`

String with the first grapheme uppercased

## Example

```ts
capitalize("hello"); // "Hello"
capitalize("éclair"); // "Éclair"
capitalize(""); // ""
```
