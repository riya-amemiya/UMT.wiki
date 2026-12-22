[umt](../wiki/globals) / toFullWidth

# Function: toFullWidth()

> **toFullWidth**(`string_`): `string`

Defined in: [String/toFullWidth.ts:18](https://github.com/riya-amemiya/UMT/blob/a985209b9f4c455166ed560610280ddb47822cfb/package/main/src/String/toFullWidth.ts#L18)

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
