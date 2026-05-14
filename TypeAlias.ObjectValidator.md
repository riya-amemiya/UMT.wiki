[umt](../wiki/globals) / ObjectValidator

# Type Alias: ObjectValidator\<T, U\>

> **ObjectValidator**\<`T`, `U`\> = (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`{ [key in keyof PickPartial<U, OptionalKeys<U>>]: PickPartial<U, OptionalKeys<U>>[key] }`\> & `object`

Defined in: [Validate/object/core.ts:27](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Validate/object/core.ts#L27)

Object validator augmented with the original `shape` map. The shape map is
exposed so derived helpers such as `pick()`, `omit()`, `partial()`, and
`required()` can compose new object validators from existing ones.

## Type Declaration

### shape

> **shape**: `T`

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/Interface.ObjectShape)

### U

`U` = `{ [key in keyof T]: ValidateType<ReturnType<T[key]>["type"]> }`
