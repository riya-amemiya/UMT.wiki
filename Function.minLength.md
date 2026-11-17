[umt](../wiki/globals) / minLength

# Function: minLength()

> **minLength**(`minLength`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/minLength.ts:14](https://github.com/riya-amemiya/UMT/blob/e78a77e666ff7db4c0a1a0ab5f9d5b192050f484/package/main/src/Validate/string/minLength.ts#L14)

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
