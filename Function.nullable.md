[umt](../wiki/globals) / nullable

# Function: nullable()

> **nullable**\<`T`, `R`\>(`validator`): (`value`) => [`NullReturn`](../wiki/Interface.NullReturn) \| `R` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`T` \| `null`, `T` \| `null`\>

Defined in: [Validate/object/nullable.ts:19](https://github.com/riya-amemiya/UMT/blob/22a444d3bceb3c17e83c12e1fd45ea63caaedd1e/package/main/src/Validate/object/nullable.ts#L19)

Wraps a validator to accept null values

## Type Parameters

### T

`T`

The type of value the wrapped validator expects

### R

`R` *extends* `object`

The return type of the wrapped validator (preserved so the inner type tag flows through)

## Parameters

### validator

(`value`) => `R`

Validator function to make nullable

## Returns

(`value`) => [`NullReturn`](../wiki/Interface.NullReturn) \| `R` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`T` \| `null`, `T` \| `null`\>

- Validator that passes for null or delegates to the wrapped validator
