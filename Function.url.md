[umt](../wiki/globals) / url

# Function: url()

> **url**(`message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/url.ts:14](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Validate/string/url.ts#L14)

Creates a validator for checking if a string is an absolute URL (RFC 3986 scheme followed by a colon)

## Parameters

### message?

`string`

Custom error message for validation failure

## Returns

[`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

- Validator for URL strings
