[umt](../wiki/globals) / maxLength

# Function: maxLength()

> **maxLength**(`maxLength`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/maxLength.ts:14](https://github.com/riya-amemiya/UMT/blob/bbc06fb73080101b3035f21666a90fb1c67561a2/package/main/src/Validate/string/maxLength.ts#L14)

Creates a validator for checking if a string's length is less than or equal to a maximum value

## Parameters

### maxLength

`number`

Maximum allowed length of the string

### message?

`string`

Custom error message for validation failure

## Returns

[`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

- Validator for maximum string length
