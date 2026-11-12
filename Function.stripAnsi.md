[umt](../wiki/globals) / stripAnsi

# Function: stripAnsi()

> **stripAnsi**(`string_`): `string`

Defined in: [String/stripAnsi.ts:13](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/String/stripAnsi.ts#L13)

Removes ANSI escape sequences (e.g. terminal color codes) from a string,
keeping the visible text. Unlike `sanitizeString`, which strips all
non-printable characters, this targets only ANSI sequences. Handles CSI
sequences (colors, cursor movement) and OSC sequences.

## Parameters

### string\_

`string`

Input string

## Returns

`string`

String without ANSI escape sequences

## Example

```ts
stripAnsi("\u001B[31mred\u001B[0m"); // "red"
```
