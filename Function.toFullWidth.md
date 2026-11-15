[umt](../wiki/globals) / toFullWidth

# Function: toFullWidth()

> **toFullWidth**(`string_`): `string`

Defined in: [String/toFullWidth.ts:20](https://github.com/riya-amemiya/UMT/blob/7416cbd9a934ce99137c1bb5ad3bba71377e15d2/package/main/src/String/toFullWidth.ts#L20)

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
