[umt](../wiki/globals) / nullable

# Function: nullable()

> **nullable**\<`T`, `R`\>(`validator`): ((`value`) => [`NullReturn`](../wiki/Interface.NullReturn) \| `R`) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`T` \| `null`, `T` \| `null`\>

Defined in: [Validate/object/nullable.ts:33](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/Validate/object/nullable.ts#L33)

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

((`value`) => [`NullReturn`](../wiki/Interface.NullReturn) \| `R`) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`T` \| `null`, `T` \| `null`\>

- Validator that passes for null or delegates to the wrapped validator
