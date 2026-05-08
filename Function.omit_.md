[umt](../wiki/globals) / omit\_

# Function: omit\_()

> **omit\_**\<`T`, `K`\>(`validator`, `keys`, `message?`): [`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<`Omit`\<`T`, `K`\[`number`\]\>\>

Defined in: [Validate/object/omit.ts:24](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/object/omit.ts#L24)

Removes the given keys from an existing object validator and returns a new
object validator covering the remaining keys.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/Interface.ObjectShape)

Original object shape

### K

`K` *extends* readonly keyof `T`[]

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

[`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<`Omit`\<`T`, `K`\[`number`\]\>\>

- New validator without omitted keys
