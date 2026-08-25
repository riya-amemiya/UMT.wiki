[umt](../wiki/globals) / minLength

# Function: minLength()

> **minLength**(`minLength`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/minLength.ts:14](https://github.com/riya-amemiya/UMT/blob/67a45ea18622428b9f304a5e4f1ca78d8ab34786/package/main/src/Validate/string/minLength.ts#L14)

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
