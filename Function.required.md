[umt](../wiki/globals) / required

# Function: required()

> **required**\<`T`\>(`validator`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<[`RequiredShape`](../wiki/TypeAlias.RequiredShape)\<`T`\>\>\> & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<[`RequiredShape`](../wiki/TypeAlias.RequiredShape)\<`T`\>\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<[`RequiredShape`](../wiki/TypeAlias.RequiredShape)\<`T`\>\>\>

Defined in: [Validate/object/required.ts:34](https://github.com/riya-amemiya/UMT/blob/22a444d3bceb3c17e83c12e1fd45ea63caaedd1e/package/main/src/Validate/object/required.ts#L34)

Strips `optional()` wrappers from every property validator of `validator`.
Validators that are not wrapped in `optional()` are kept as-is.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/Interface.ObjectShape)

Original object shape

## Parameters

### validator

[`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<`T`\>

Source object validator

### message?

`string`

Custom error message for the new validator

## Returns

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<[`RequiredShape`](../wiki/TypeAlias.RequiredShape)\<`T`\>\>\> & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<[`RequiredShape`](../wiki/TypeAlias.RequiredShape)\<`T`\>\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<[`RequiredShape`](../wiki/TypeAlias.RequiredShape)\<`T`\>\>\>

- New validator where every optional layer is removed
