[umt](../wiki/globals) / pick\_

# Function: pick\_()

> **pick\_**\<`T`, `K`\>(`validator`, `keys`, `message?`): [`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<`Pick`\<`T`, `K`\[`number`\]\>\>

Defined in: [Validate/object/pick.ts:23](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/object/pick.ts#L23)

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

[`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<`Pick`\<`T`, `K`\[`number`\]\>\>

- New validator scoped to picked keys
