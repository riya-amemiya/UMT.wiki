[umt](../wiki/globals) / object

# Function: object()

> **object**\<`T`, `U`\>(`option?`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<\{ \[key in string \| number \| symbol\]: PickPartial\<U, OptionalKeys\<U\>\>\[key\] \}\>

Defined in: [Validate/object/core.ts:21](https://github.com/riya-amemiya/UMT/blob/c3647caa8434cf83f7679e81e83af0acd822f136/package/main/src/Validate/object/core.ts#L21)

Creates an object validator with property-specific validation rules

## Type Parameters

### T

`T` *extends* `object`

Object type containing validation functions for each property

### U

`U` = \{ \[key in string \| number \| symbol\]: ValidateType\<ReturnType\<T\[key\]\>\["type"\]\> \}

## Parameters

### option?

`T` = `...`

Object containing validation functions for each property

### message?

`string`

Custom error message for object type validation

## Returns

- Validator function that checks if the value is an object and validates its properties

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<\{ \[key in string \| number \| symbol\]: PickPartial\<U, OptionalKeys\<U\>\>\[key\] \}\>
