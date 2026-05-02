[umt](../wiki/globals) / Formatter

# Type Alias: Formatter

> **Formatter** = (`value`, ...`arguments_`) => `string`

Defined in: [types/string/formatString/formatter.ts:13](https://github.com/riya-amemiya/UMT/blob/1e3b7ccc3e61eab28cca07c6791367f9292cb982/package/main/src/types/string/formatString/formatter.ts#L13)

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
