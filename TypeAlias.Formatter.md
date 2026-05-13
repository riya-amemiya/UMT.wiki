[umt](../wiki/globals) / Formatter

# Type Alias: Formatter

> **Formatter** = (`value`, ...`arguments_`) => `string`

Defined in: [types/string/formatString/formatter.ts:13](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/types/string/formatString/formatter.ts#L13)

Function type for formatString formatter functions.

## Parameters

### value

`unknown`

The value to be formatted

### arguments\_

...`string`[]

Additional string arguments passed to the formatter

## Returns

`string`

Formatted string representation of the value

## Example

```ts
const upperFormatter: Formatter = (value) => String(value).toUpperCase();
const padFormatter: Formatter = (value, length = "2", char = "0") =>
  String(value).padStart(Number(length), char);
```
