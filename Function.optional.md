[umt](../wiki/globals) / optional

# Function: optional()

> **optional**\<`T`, `R`\>(`validator`): [`OptionalValidator`](../wiki/TypeAlias.OptionalValidator)\<`T`, `R`\>

Defined in: [Validate/object/optional.ts:32](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/object/optional.ts#L32)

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
