[umt](../wiki/globals) / nullable

# Function: nullable()

> **nullable**\<`T`, `R`\>(`validator`): (`value`) => `NullReturn` \| `R`

Defined in: [Validate/object/nullable.ts:14](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/object/nullable.ts#L14)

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

- Validator that passes for null or delegates to the wrapped validator

(`value`) => `NullReturn` \| `R`
