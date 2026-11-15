[umt](../wiki/globals) / regexMatch

# Function: regexMatch()

> **regexMatch**(`pattern`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/regexMatch.ts:14](https://github.com/riya-amemiya/UMT/blob/7416cbd9a934ce99137c1bb5ad3bba71377e15d2/package/main/src/Validate/string/regexMatch.ts#L14)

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
