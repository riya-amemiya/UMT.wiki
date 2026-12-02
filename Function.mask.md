[umt](../wiki/globals) / mask

# Function: mask()

> **mask**(`string_`, `options?`): `string`

Defined in: [String/mask.ts:27](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/String/mask.ts#L27)

Masks the middle portion of a string with a fill character, preserving the
leading and trailing visible counts. Surrogate-pair safe.

## Parameters

### string\_

`string`

Input string

### options?

[`MaskOptions`](../wiki/Interface.MaskOptions) = `{}`

Visible-character counts and mask char

## Returns

`string`

Masked string

## Example

```ts
mask("1234567890", { start: 2, end: 4 }); // "12****7890"
mask("secret"); // "s****t"
```
