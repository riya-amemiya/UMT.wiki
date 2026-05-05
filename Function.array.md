[umt](../wiki/globals) / array

# Function: array()

> **array**\<`A`, `O`\>(`option?`, `message?`): (`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`A`[]\>

Defined in: [Validate/array/core.ts:22](https://github.com/riya-amemiya/UMT/blob/47269c6ca3ed1bd79671aaa8d7210bbbde2d4b22/package/main/src/Validate/array/core.ts#L22)

Creates an array validator with type-specific validation rules

## Type Parameters

### A

`A` *extends* `string` \| `number` \| `boolean`

Type of array elements (string | number | boolean)

### O

`O` *extends* \{ \[P in "string" \| "number" \| "boolean"\]: (value: ValidateType\<P\>) =\> ValidateCoreReturnType\<ValidateType\<P\>\> \} = \{ \[P in "string" \| "number" \| "boolean"\]: (value: ValidateType\<P\>) =\> ValidateCoreReturnType\<ValidateType\<P\>\> \}

Object containing validation functions for each type

## Parameters

### option?

`O` = `...`

Validation functions for each type

### message?

`string`

Custom error message for array type validation

## Returns

- Validator function for arrays

(`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`A`[]\>
