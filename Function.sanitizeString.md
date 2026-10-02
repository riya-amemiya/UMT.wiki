[umt](../wiki/globals) / sanitizeString

# Function: sanitizeString()

> **sanitizeString**(`string_`): `string`

Defined in: [String/sanitizeString.ts:8](https://github.com/riya-amemiya/UMT/blob/3ef32d37219802816ac5ead8f282445f3169337c/package/main/src/String/sanitizeString.ts#L8)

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
