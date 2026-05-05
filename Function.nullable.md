[umt](../wiki/globals) / nullable

# Function: nullable()

> **nullable**\<`T`\>(`validator`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T` \| `null`\>

Defined in: [Validate/object/nullable.ts:9](https://github.com/riya-amemiya/UMT/blob/47269c6ca3ed1bd79671aaa8d7210bbbde2d4b22/package/main/src/Validate/object/nullable.ts#L9)

Wraps a validator to accept null values

## Type Parameters

### T

`T`

The type of value the wrapped validator expects

## Parameters

### validator

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`\>

Validator function to make nullable

## Returns

- Validator that passes for null or delegates to the wrapped validator

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T` \| `null`\>
