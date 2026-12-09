[umt](../wiki/globals) / oneOf

# Function: oneOf()

> **oneOf**\<`T`\>(`values`, `message?`): (`value`) => [`OneOfReturnType`](../wiki/Interface.OneOfReturnType)\<`T`\[`number`\]\>

Defined in: [Validate/string/oneOf.ts:38](https://github.com/riya-amemiya/UMT/blob/1c4ef6bc3b51337cb5e090e135ddbca31e7ce8ee/package/main/src/Validate/string/oneOf.ts#L38)

Creates a top-level validator that checks if a string value is one of the
given allowed literal values. The literal union is captured via `const T`
and exposed through the `OneOfReturnType<T[number]>` return type.

## Type Parameters

### T

`T` *extends* readonly `string`[]

The tuple of allowed string literals

## Parameters

### values

`T`

The tuple of allowed string values

### message?

`string` = `""`

Custom error message for validation failure

## Returns

A validator function from `string` to `OneOfReturnType<T[number]>`

(`value`) => [`OneOfReturnType`](../wiki/Interface.OneOfReturnType)\<`T`\[`number`\]\>
