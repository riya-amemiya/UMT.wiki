[umt](../wiki/globals) / omitKeys

# Function: omitKeys()

> **omitKeys**\<`T`, `K`\>(`validator`, `keys`, `message?`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Omit`\<`T`, `K`\[`number`\]\>\>\>) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Omit`\<`T`, `K`\[`number`\]\>\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<`Omit`\<`T`, `K`\[`number`\]\>\>\>

Defined in: [Validate/object/omitKeys.ts:31](https://github.com/riya-amemiya/UMT/blob/b28d35480d3ac8e3e5904292999b8db056b366de/package/main/src/Validate/object/omitKeys.ts#L31)

Removes the given keys from an existing object validator and returns a new
object validator covering the remaining keys.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/Interface.ObjectShape)

Original object shape

### K

`K` *extends* readonly (keyof `T`)[]

Tuple of keys to omit from the original shape

## Parameters

### validator

[`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<`T`\>

Source object validator

### keys

`K`

Keys to drop from the new validator

### message?

`string`

Custom error message for the omitted validator

## Returns

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Omit`\<`T`, `K`\[`number`\]\>\>\>) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Omit`\<`T`, `K`\[`number`\]\>\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<`Omit`\<`T`, `K`\[`number`\]\>\>\>

- New validator without omitted keys
