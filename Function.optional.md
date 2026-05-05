[umt](../wiki/globals) / optional

# Function: optional()

> **optional**\<`T`\>(`validator`): (`value?`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T` \| `undefined`\>

Defined in: [Validate/object/optional.ts:9](https://github.com/riya-amemiya/UMT/blob/47269c6ca3ed1bd79671aaa8d7210bbbde2d4b22/package/main/src/Validate/object/optional.ts#L9)

Wraps a validator to accept undefined values

## Type Parameters

### T

`T`

The type of value the wrapped validator expects

## Parameters

### validator

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`\>

Validator function to make optional

## Returns

- Validator that passes for undefined or delegates to the wrapped validator

(`value?`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T` \| `undefined`\>
