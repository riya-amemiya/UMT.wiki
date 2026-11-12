[umt](../wiki/globals) / partial

# Function: partial()

> **partial**\<`T`\>(`validator`, `message?`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>\>) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>\>

Defined in: [Validate/object/partial.ts:38](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/Validate/object/partial.ts#L38)

Wraps every property validator of `validator` with `optional()`. Validators
that are already optional are kept as-is so the wrapper stays idempotent.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/TypeAlias.ObjectShape)

Original object shape

## Parameters

### validator

[`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<`T`\>

Source object validator

### message?

`string`

Custom error message for the new validator

## Returns

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>\>) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>\>

- New validator where every key accepts undefined
