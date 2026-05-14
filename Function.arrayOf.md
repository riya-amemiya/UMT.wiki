[umt](../wiki/globals) / arrayOf

# Function: arrayOf()

> **arrayOf**\<`V`\>(`validator`, `message?`): (`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`ArrayOfExtractValidatedType`](../wiki/TypeAlias.ArrayOfExtractValidatedType)\<`V`\>[]\>

Defined in: [Validate/array/arrayOf.ts:22](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Validate/array/arrayOf.ts#L22)

Creates an array validator that validates every element with a single validator

## Type Parameters

### V

`V` *extends* (`value`) => `object`

The validator function applied to each element (its return `type` field carries the element type)

## Parameters

### validator

`V`

Validator applied to each element (e.g. an object validator)

### message?

`string`

Custom error message for array type validation

## Returns

- Validator function for arrays whose elements satisfy the given validator

(`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`ArrayOfExtractValidatedType`](../wiki/TypeAlias.ArrayOfExtractValidatedType)\<`V`\>[]\>
