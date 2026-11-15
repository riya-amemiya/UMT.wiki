[umt](../wiki/globals) / indent

# Function: indent()

> **indent**(`string_`, `count`, `char?`): `string`

Defined in: [String/indent.ts:13](https://github.com/riya-amemiya/UMT/blob/976c1f6ca6c9a290714391d898e5e9de39f2781c/package/main/src/String/indent.ts#L13)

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
