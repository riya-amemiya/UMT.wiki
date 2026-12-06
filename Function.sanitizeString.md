[umt](../wiki/globals) / sanitizeString

# Function: sanitizeString()

> **sanitizeString**(`string_`): `string`

Defined in: [String/sanitizeString.ts:8](https://github.com/riya-amemiya/UMT/blob/9099e73f1cbc5814e4c796613bb343c5380fddc2/package/main/src/String/sanitizeString.ts#L8)

Sanitizes a string by removing non-printable characters.
This is useful for cleaning up output from external commands before displaying it in the terminal.
It allows printable ASCII characters (space to tilde), newlines, carriage returns, and tabs.

## Parameters

### string\_

`string`

The string to sanitize.

## Returns

`string`

The sanitized string.
