[umt](../wiki/globals) / pickKeys

# Function: pickKeys()

> **pickKeys**\<`T`, `K`\>(`validator`, `keys`, `message?`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>\>) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>\>

Defined in: [Validate/object/pickKeys.ts:30](https://github.com/riya-amemiya/UMT/blob/1b431e1b20ae8ed229233aa2d32f7fd5f67413fe/package/main/src/Validate/object/pickKeys.ts#L30)

Picks the given keys from an existing object validator and returns a new
object validator covering only those keys.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/TypeAlias.ObjectShape)

Original object shape

### K

`K` *extends* readonly (keyof `T`)[]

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

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>\>) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>\>

- New validator scoped to picked keys
