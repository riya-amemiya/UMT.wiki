[umt](../wiki/globals) / required

# Function: required()

> **required**\<`T`\>(`validator`, `message?`): [`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<[`RequiredShape`](../wiki/TypeAlias.RequiredShape)\<`T`\>\>

Defined in: [Validate/object/required.ts:28](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Validate/object/required.ts#L28)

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

[`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<[`RequiredShape`](../wiki/TypeAlias.RequiredShape)\<`T`\>\>

- New validator where every optional layer is removed
