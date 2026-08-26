[umt](../wiki/globals) / regexMatch

# Function: regexMatch()

> **regexMatch**(`pattern`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/regexMatch.ts:14](https://github.com/riya-amemiya/UMT/blob/5c9deca8589e6647c671a60edae3fc65f9604311/package/main/src/Validate/string/regexMatch.ts#L14)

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
