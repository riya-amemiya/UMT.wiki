[umt](../wiki/globals) / arrayOf

# Function: arrayOf()

> **arrayOf**\<`V`\>(`validator`, `message?`): (`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`ExtractValidatedType`\<`V`\>[]\>

Defined in: [Validate/array/arrayOf.ts:20](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/array/arrayOf.ts#L20)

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

(`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`ExtractValidatedType`\<`V`\>[]\>
