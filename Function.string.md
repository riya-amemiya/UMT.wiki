[umt](../wiki/globals) / string

# Function: string()

> **string**\<`T`\>(`option?`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`string`\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`string`, `string`\>

Defined in: [Validate/string/core.ts:23](https://github.com/riya-amemiya/UMT/blob/67a45ea18622428b9f304a5e4f1ca78d8ab34786/package/main/src/Validate/string/core.ts#L23)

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

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`string`\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`string`, `string`\>

- Validator function that checks if the value is a string and applies validation rules
