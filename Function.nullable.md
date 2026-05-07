[umt](../wiki/globals) / nullable

# Function: nullable()

> **nullable**\<`T`\>(`validator`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T` \| `null`\>

Defined in: [Validate/object/nullable.ts:9](https://github.com/riya-amemiya/UMT/blob/c3647caa8434cf83f7679e81e83af0acd822f136/package/main/src/Validate/object/nullable.ts#L9)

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
