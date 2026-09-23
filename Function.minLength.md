[umt](../wiki/globals) / minLength

# Function: minLength()

> **minLength**(`minLength`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/minLength.ts:14](https://github.com/riya-amemiya/UMT/blob/30eba28d0a52ad9af9796b274fa4223fbfcc94c0/package/main/src/Validate/string/minLength.ts#L14)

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
