[umt](../wiki/globals) / pickKeys

# Function: pickKeys()

> **pickKeys**\<`T`, `K`\>(`validator`, `keys`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>\> & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>, [`InferObject`](../wiki/TypeAlias.InferObject)\<`Pick`\<`T`, `K`\[`number`\]\>\>\>

Defined in: [Validate/object/pickKeys.ts:30](https://github.com/riya-amemiya/UMT/blob/73d4d578dd105d373c8d81a4f97bad8012cad158/package/main/src/Validate/object/pickKeys.ts#L30)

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
