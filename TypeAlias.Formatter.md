[umt](../wiki/globals) / Formatter

# Type Alias: Formatter

> **Formatter** = (`value`, ...`arguments_`) => `string`

Defined in: [types/string/formatString/formatter.ts:13](https://github.com/riya-amemiya/UMT/blob/11a045e9378b031ef60720d5f775e6fa3181dd3a/package/main/src/types/string/formatString/formatter.ts#L13)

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
