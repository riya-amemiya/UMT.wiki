[umt](../wiki/globals) / sanitizeString

# Function: sanitizeString()

> **sanitizeString**(`string_`): `string`

Defined in: [String/sanitizeString.ts:8](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/String/sanitizeString.ts#L8)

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
