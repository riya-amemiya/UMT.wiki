[umt](../wiki/globals) / regexMatch

# Function: regexMatch()

> **regexMatch**(`pattern`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/regexMatch.ts:14](https://github.com/riya-amemiya/UMT/blob/5a488e8a789a2158af86bc5d93cbf0d91798653f/package/main/src/Validate/string/regexMatch.ts#L14)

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
