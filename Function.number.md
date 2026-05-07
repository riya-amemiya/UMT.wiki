[umt](../wiki/globals) / number

# Function: number()

> **number**\<`T`\>(`option?`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`number`\>

Defined in: [Validate/number/core.ts:16](https://github.com/riya-amemiya/UMT/blob/c3647caa8434cf83f7679e81e83af0acd822f136/package/main/src/Validate/number/core.ts#L16)

Creates a number validator with optional validation rules

## Type Parameters

### T

`T` *extends* [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`number`\>[]

Array of validation rules for numbers

## Parameters

### option?

`T`

Array of validation functions to apply

### message?

`string`

Custom error message for type validation

## Returns

- Validator function that checks if the value is a number and applies validation rules

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`number`\>
