[umt](../wiki/globals) / object

# Function: object()

> **object**\<`T`\>(`option?`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<\{ \[key in string \| number \| symbol\]: PickPartial\<\{ \[key in string \| number \| symbol\]: ValidateType\<ReturnType\<(...)\[(...)\]\>\["type"\]\> \}, OptionalKeys\<\{ \[key in string \| number \| symbol\]: ValidateType\<ReturnType\<(...)\>\["type"\]\> \}\>\>\[key\] \}\> & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`unknown`, `unknown`\>

Defined in: [Validate/object/core.ts:59](https://github.com/riya-amemiya/UMT/blob/39263e650c25e35def676313b10f8ed0432b798e/package/main/src/Validate/object/core.ts#L59)

Creates an object validator with property-specific validation rules

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/Interface.ObjectShape)

Object type containing validation functions for each property

## Parameters

### option?

`T` = `...`

Object containing validation functions for each property

### message?

`string`

Custom error message for object type validation

## Returns

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<\{ \[key in string \| number \| symbol\]: PickPartial\<\{ \[key in string \| number \| symbol\]: ValidateType\<ReturnType\<(...)\[(...)\]\>\["type"\]\> \}, OptionalKeys\<\{ \[key in string \| number \| symbol\]: ValidateType\<ReturnType\<(...)\>\["type"\]\> \}\>\>\[key\] \}\> & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`unknown`, `unknown`\>

- Validator function with `.shape` attached so it can compose with `pick()`, `omit()`, `partial()`, and `required()`
