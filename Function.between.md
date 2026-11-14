[umt](../wiki/globals) / between

# Function: between()

> **between**(`min`, `max`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`number`\>

Defined in: [Validate/number/between.ts:15](https://github.com/riya-amemiya/UMT/blob/894d54b9491f96056d956f3afef2c454fd407e06/package/main/src/Validate/number/between.ts#L15)

Creates a validator for checking if a number is greater than or equal to a minimum value and less than or equal to a maximum value

## Parameters

### min

`number`

Minimum allowed value (inclusive)

### max

`number`

Maximum allowed value (inclusive)

### message?

`string`

Custom error message for validation failure

## Returns

[`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`number`\>

- Validator for inclusive range check
