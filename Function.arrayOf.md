[umt](../wiki/globals) / arrayOf

# Function: arrayOf()

> **arrayOf**\<`T`, `R`\>(`validator`, `message?`): (`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`[]\>

Defined in: [Validate/array/arrayOf.ts:12](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/array/arrayOf.ts#L12)

Creates an array validator that validates every element with a single validator

## Type Parameters

### T

`T`

Element type validated by the wrapped validator

### R

`R` *extends* `object`

The return type of the wrapped validator (preserved so the inner type tag flows through)

## Parameters

### validator

(`value`) => `R`

Validator applied to each element (e.g. an object validator)

### message?

`string`

Custom error message for array type validation

## Returns

- Validator function for arrays whose elements satisfy the given validator

(`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`[]\>
