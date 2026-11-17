[umt](../wiki/globals) / lengthBetween

# Function: lengthBetween()

> **lengthBetween**(`min`, `max`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/lengthBetween.ts:15](https://github.com/riya-amemiya/UMT/blob/d3594f4b9ac0ae4412578532c0a7ca60b78184d7/package/main/src/Validate/string/lengthBetween.ts#L15)

Creates a validator for checking if a string's length is greater than or equal to a minimum value and less than or equal to a maximum value

## Parameters

### min

`number`

Minimum allowed length of the string (inclusive)

### max

`number`

Maximum allowed length of the string (inclusive)

### message?

`string`

Custom error message for validation failure

## Returns

[`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

- Validator for inclusive string length range
