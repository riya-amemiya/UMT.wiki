[umt](../wiki/globals) / indent

# Function: indent()

> **indent**(`string_`, `count`, `char?`): `string`

Defined in: [String/indent.ts:13](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/String/indent.ts#L13)

Prefixes every non-empty line with count repetitions of char.
Empty lines are left untouched, which makes this the inverse of dedent.
A negative count is treated as 0.

## Parameters

### string\_

`string`

The string to indent

### count

`number`

The number of times char is repeated per line

### char?

`string` = `" "`

The indentation unit (default: " ")

## Returns

`string`

The indented string

## Example

```ts
indent("line1\nline2", 2); // "  line1\n  line2"
indent("a\n\nb", 1, "\t"); // "\ta\n\n\tb"
```
