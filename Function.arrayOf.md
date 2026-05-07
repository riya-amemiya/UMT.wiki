[umt](../wiki/globals) / arrayOf

# Function: arrayOf()

> **arrayOf**\<`T`\>(`validator`, `message?`): (`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`[]\>

Defined in: [Validate/array/arrayOf.ts:11](https://github.com/riya-amemiya/UMT/blob/c3647caa8434cf83f7679e81e83af0acd822f136/package/main/src/Validate/array/arrayOf.ts#L11)

Creates an array validator that validates every element with a single validator

## Type Parameters

### T

`T`

Element type validated by the wrapped validator

## Parameters

### validator

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`\>

Validator applied to each element (e.g. an object validator)

### message?

`string`

Custom error message for array type validation

## Returns

- Validator function for arrays whose elements satisfy the given validator

(`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`[]\>
