[umt](../wiki/globals) / number

# Function: number()

> **number**\<`T`\>(`option?`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`number`\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`number`, `number`\>

Defined in: [Validate/number/core.ts:23](https://github.com/riya-amemiya/UMT/blob/7d8a0b8a8497d17798bc6b89dfb84b172d14cb61/package/main/src/Validate/number/core.ts#L23)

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

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`number`\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`number`, `number`\>

- Validator function that checks if the value is a number and applies validation rules
