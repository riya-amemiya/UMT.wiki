[umt](../wiki/globals) / partial

# Function: partial()

> **partial**\<`T`\>(`validator`, `message?`): [`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>

Defined in: [Validate/object/partial.ts:32](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Validate/object/partial.ts#L32)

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

[`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<[`PartialShape`](../wiki/TypeAlias.PartialShape)\<`T`\>\>

- New validator where every key accepts undefined
