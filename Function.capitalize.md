[umt](../wiki/globals) / capitalize

# Function: capitalize()

> **capitalize**(`string_`): `string`

Defined in: [String/capitalize.ts:12](https://github.com/riya-amemiya/UMT/blob/35b2562959c1d55779a272300fe68a62ee48b68d/package/main/src/String/capitalize.ts#L12)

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
