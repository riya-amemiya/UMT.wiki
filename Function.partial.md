[umt](../wiki/globals) / partial

# Function: partial()

> **partial**\<`T`\>(`validator`, `message?`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>\>) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>\>

Defined in: [Validate/object/partial.ts:38](https://github.com/riya-amemiya/UMT/blob/b28d35480d3ac8e3e5904292999b8db056b366de/package/main/src/Validate/object/partial.ts#L38)

Wraps every property validator of `validator` with `optional()`. Validators
that are already optional are kept as-is so the wrapper stays idempotent.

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

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>\>) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>\>

- New validator where every key accepts undefined
