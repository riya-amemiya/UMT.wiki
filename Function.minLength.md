[umt](../wiki/globals) / minLength

# Function: minLength()

> **minLength**(`minLength`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/minLength.ts:14](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/Validate/string/minLength.ts#L14)

Creates a validator for checking if a string's length is greater than or equal to a minimum value

## Parameters

### minLength

`number`

Minimum allowed length of the string

### message?

`string`

Custom error message for validation failure

## Returns

[`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

- Validator for minimum string length
