[umt](../wiki/globals) / oneOf

# Function: oneOf()

> **oneOf**\<`T`\>(`values`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/oneOf.ts:19](https://github.com/riya-amemiya/UMT/blob/32d7a302f70218409a45b4e07eb17b8729670c17/package/main/src/Validate/string/oneOf.ts#L19)

Creates a validator for checking if a string is included in the given
allowed values. Equivalent to checking membership in a string literal
union type.

## Type Parameters

### T

`T` *extends* `string`

The allowed string literal type

## Parameters

### values

readonly `T`[]

The list of allowed string values

### message?

`string`

Custom error message for validation failure

## Returns

[`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

- Validator for allowed string values
