[umt](../wiki/globals) / length\_

# Function: length\_()

> **length\_**(`length`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/length.ts:15](https://github.com/riya-amemiya/UMT/blob/47269c6ca3ed1bd79671aaa8d7210bbbde2d4b22/package/main/src/Validate/string/length.ts#L15)

Creates a validator for checking if a string has an exact length
Note: The function name has an underscore suffix to avoid conflict with the `length` property

## Parameters

### length

`number`

The exact length that the string should have

### message?

`string`

Custom error message for validation failure

## Returns

[`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

- Validator for string length
