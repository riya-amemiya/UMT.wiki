[umt](../wiki/globals) / optional

# Function: optional()

> **optional**\<`T`, `R`\>(`validator`): [`OptionalValidator`](../wiki/TypeAlias.OptionalValidator)\<`T`, `R`\>

Defined in: [Validate/object/optional.ts:32](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Validate/object/optional.ts#L32)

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

[`OptionalValidator`](../wiki/TypeAlias.OptionalValidator)\<`T`, `R`\>

- Validator that passes for undefined or delegates to the wrapped validator
