[umt](../wiki/globals) / mask

# Function: mask()

> **mask**(`string_`, `options?`): `string`

Defined in: [String/mask.ts:21](https://github.com/riya-amemiya/UMT/blob/47269c6ca3ed1bd79671aaa8d7210bbbde2d4b22/package/main/src/String/mask.ts#L21)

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
