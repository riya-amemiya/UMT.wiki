[umt](../wiki/globals) / optional

# Function: optional()

> **optional**\<`T`, `R`\>(`validator`): ((`value?`) => [`UndefinedReturn`](../wiki/Interface.UndefinedReturn) \| `R`) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`T` \| `undefined`, `T` \| `undefined`\>

Defined in: [Validate/object/optional.ts:37](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/Validate/object/optional.ts#L37)

Wraps a validator to accept undefined values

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

Validator function to make optional

## Returns

((`value?`) => [`UndefinedReturn`](../wiki/Interface.UndefinedReturn) \| `R`) & `object` & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`T` \| `undefined`, `T` \| `undefined`\>

- Validator that passes for undefined or delegates to the wrapped validator
