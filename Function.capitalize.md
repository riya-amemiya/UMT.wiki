[umt](../wiki/globals) / capitalize

# Function: capitalize()

> **capitalize**(`string_`): `string`

Defined in: [String/capitalize.ts:12](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/String/capitalize.ts#L12)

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
