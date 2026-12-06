[umt](../wiki/globals) / arrayOf

# Function: arrayOf()

> **arrayOf**\<`V`\>(`validator`, `message?`): ((`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`ArrayOfExtractValidatedType`](../wiki/TypeAlias.ArrayOfExtractValidatedType)\<`V`\>[]\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`ArrayOfExtractValidatedType`](../wiki/TypeAlias.ArrayOfExtractValidatedType)\<`V`\>[], [`ArrayOfExtractValidatedType`](../wiki/TypeAlias.ArrayOfExtractValidatedType)\<`V`\>[]\>

Defined in: [Validate/array/arrayOf.ts:26](https://github.com/riya-amemiya/UMT/blob/9099e73f1cbc5814e4c796613bb343c5380fddc2/package/main/src/Validate/array/arrayOf.ts#L26)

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

`string` = `""`

Custom error message for array type validation

## Returns

((`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`ArrayOfExtractValidatedType`](../wiki/TypeAlias.ArrayOfExtractValidatedType)\<`V`\>[]\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`ArrayOfExtractValidatedType`](../wiki/TypeAlias.ArrayOfExtractValidatedType)\<`V`\>[], [`ArrayOfExtractValidatedType`](../wiki/TypeAlias.ArrayOfExtractValidatedType)\<`V`\>[]\>

- Validator function for arrays whose elements satisfy the given validator
