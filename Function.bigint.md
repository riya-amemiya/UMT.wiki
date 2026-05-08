[umt](../wiki/globals) / bigint

# Function: bigint()

> **bigint**\<`T`\>(`option?`, `message?`): (`value`) => [`BigIntReturnType`](../wiki/Interface.BigIntReturnType)

Defined in: [Validate/bigint/core.ts:27](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/bigint/core.ts#L27)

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

`string`

Custom error message for type validation

## Returns

- Validator function that checks if the value is a bigint and applies validation rules

(`value`) => [`BigIntReturnType`](../wiki/Interface.BigIntReturnType)
