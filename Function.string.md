[umt](../wiki/globals) / string

# Function: string()

> **string**\<`T`\>(`option?`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`string`\>

Defined in: [Validate/string/core.ts:17](https://github.com/riya-amemiya/UMT/blob/c3647caa8434cf83f7679e81e83af0acd822f136/package/main/src/Validate/string/core.ts#L17)

Creates a string validator with optional validation rules

## Type Parameters

### T

`T` *extends* [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>[]

Array of validation rules for strings

## Parameters

### option?

`T`

Array of validation functions to apply

### message?

`string`

Custom error message for type validation

## Returns

- Validator function that checks if the value is a string and applies validation rules

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`string`\>
