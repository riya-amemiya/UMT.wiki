[umt](../wiki/globals) / string

# Function: string()

> **string**\<`T`\>(`option?`, `message?`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`string`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`string`, `string`\>

Defined in: [Validate/string/core.ts:23](https://github.com/riya-amemiya/UMT/blob/8e280225c278e4362e398371881a4664d4bdac06/package/main/src/Validate/string/core.ts#L23)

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

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`string`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`string`, `string`\>

- Validator function that checks if the value is a string and applies validation rules
