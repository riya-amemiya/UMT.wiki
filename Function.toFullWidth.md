[umt](../wiki/globals) / toFullWidth

# Function: toFullWidth()

> **toFullWidth**(`string_`): `string`

Defined in: [String/toFullWidth.ts:10](https://github.com/riya-amemiya/UMT/blob/a1b5d46465ba67217538ca2c48727b011b0ef1d1/package/main/src/String/toFullWidth.ts#L10)

Convert half-width alphanumeric characters to full-width characters.
Inverse of `toHalfWidth`; only digits, uppercase and lowercase ASCII
letters are converted.

## Parameters

### string\_

`string`

String to convert

## Returns

`string`

- Converted string

## Example

```ts
toFullWidth("Abc123"); // "Ａｂｃ１２３"
```
