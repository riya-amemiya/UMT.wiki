[umt](../wiki/globals) / bigint

# Function: bigint()

> **bigint**\<`T`\>(`option?`, `message?`): ((`value`) => [`BigIntReturnType`](../wiki/Interface.BigIntReturnType)) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`bigint`, `bigint`\>

Defined in: [Validate/bigint/core.ts:31](https://github.com/riya-amemiya/UMT/blob/82ddca37cdb414a012c30f28c7b94672a7262ffc/package/main/src/Validate/bigint/core.ts#L31)

Creates a bigint validator with optional validation rules

## Type Parameters

### T

`T` *extends* [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`bigint`\>[]

Array of validation rules for bigints

## Parameters

### option?

`T` = `...`

Array of validation functions to apply

### message?

`string` = `""`

Custom error message for type validation

## Returns

((`value`) => [`BigIntReturnType`](../wiki/Interface.BigIntReturnType)) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`bigint`, `bigint`\>

- Validator function that checks if the value is a bigint and applies validation rules
