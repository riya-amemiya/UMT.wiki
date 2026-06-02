[umt](../wiki/globals) / stripAnsi

# Function: stripAnsi()

> **stripAnsi**(`string_`): `string`

Defined in: [String/stripAnsi.ts:13](https://github.com/riya-amemiya/UMT/blob/684ca88f8d24e169f1e360c24a3c3e9734b6d88f/package/main/src/String/stripAnsi.ts#L13)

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
