[umt](../wiki/globals) / pick\_

# Function: pick\_()

> **pick\_**\<`T`, `K`\>(`validator`, `keys`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>\> & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>\>

Defined in: [Validate/object/pick.ts:29](https://github.com/riya-amemiya/UMT/blob/9be9ea844af24d78472a0bdf14c68f8a0884c4cc/package/main/src/Validate/object/pick.ts#L29)

Picks the given keys from an existing object validator and returns a new
object validator covering only those keys.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/Interface.ObjectShape)

Original object shape

### K

`K` *extends* readonly keyof `T`[]

Tuple of keys to pick from the original shape

## Parameters

### validator

[`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<`T`\>

Source object validator

### keys

`K`

Keys to retain on the new validator

### message?

`string`

Custom error message for the picked validator

## Returns

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>\> & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>\>

- New validator scoped to picked keys
