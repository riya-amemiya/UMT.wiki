[umt](../wiki/globals) / mask

# Function: mask()

> **mask**(`string_`, `options?`): `string`

Defined in: [String/mask.ts:28](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/String/mask.ts#L28)

Masks the middle portion of a string with a fill character, preserving the
leading and trailing visible counts. Surrogate-pair safe.
A fraction of a visible count is dropped.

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
