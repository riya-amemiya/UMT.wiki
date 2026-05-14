[umt](../wiki/globals) / object

# Function: object()

> **object**\<`T`\>(`option?`, `message?`): [`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<`T`\>

Defined in: [Validate/object/core.ts:55](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Validate/object/core.ts#L55)

Creates an object validator with property-specific validation rules

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/Interface.ObjectShape)

Object type containing validation functions for each property

## Parameters

### option?

`T` = `...`

Object containing validation functions for each property

### message?

`string`

Custom error message for object type validation

## Returns

[`ObjectValidator`](../wiki/TypeAlias.ObjectValidator)\<`T`\>

- Validator function with `.shape` attached so it can compose with `pick()`, `omit()`, `partial()`, and `required()`
