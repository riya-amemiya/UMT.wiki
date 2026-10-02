[umt](../wiki/globals) / regexMatch

# Function: regexMatch()

> **regexMatch**(`pattern`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/regexMatch.ts:14](https://github.com/riya-amemiya/UMT/blob/3ef32d37219802816ac5ead8f282445f3169337c/package/main/src/Validate/string/regexMatch.ts#L14)

Creates a validator for checking if a string matches a regular expression pattern

## Parameters

### pattern

`RegExp`

Regular expression pattern to match against

### message?

`string`

Custom error message for validation failure

## Returns

[`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

- Validator for regular expression matching
