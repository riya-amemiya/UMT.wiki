[umt](../wiki/globals) / object

# Function: object()

> **object**\<`T`\>(`option?`, `message?`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`T`\>\>) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`T`\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<`T`\>\>

Defined in: [Validate/object/core.ts:71](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/Validate/object/core.ts#L71)

Creates an object validator with property-specific validation rules

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/TypeAlias.ObjectShape)

Object type containing validation functions for each property

## Parameters

### option?

`T` = `...`

Object containing validation functions for each property

### message?

`string` = `""`

Custom error message for object type validation

## Returns

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`T`\>\>) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`T`\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<`T`\>\>

- Validator function with `.shape` attached so it can compose with `pick()`, `omit()`, `partial()`, and `required()`
