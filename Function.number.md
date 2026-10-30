[umt](../wiki/globals) / number

# Function: number()

> **number**\<`T`\>(`option?`, `message?`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`number`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`number`, `number`\>

Defined in: [Validate/number/core.ts:23](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/Validate/number/core.ts#L23)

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

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`number`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`number`, `number`\>

- Validator function that checks if the value is a number and applies validation rules
