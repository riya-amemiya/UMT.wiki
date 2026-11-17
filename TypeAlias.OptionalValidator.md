[umt](../wiki/globals) / OptionalValidator

# Type Alias: OptionalValidator\<T, R\>

> **OptionalValidator**\<`T`, `R`\> = ((`value?`) => `R` \| [`UndefinedReturn`](../wiki/Interface.UndefinedReturn)) & `object`

Defined in: [Validate/object/optional.ts:18](https://github.com/riya-amemiya/UMT/blob/e78a77e666ff7db4c0a1a0ab5f9d5b192050f484/package/main/src/Validate/object/optional.ts#L18)

Optional validator augmented with a reference to the wrapped validator,
used by `required()` to unwrap optional layers when rebuilding a shape

## Type Parameters

### T

`T`

The type of value the wrapped validator expects

### R

`R` *extends* `object` = \{ `message`: `string`; `type`: `unknown`; `validate`: `boolean`; \}

The return type of the wrapped validator (preserved so the inner type tag flows through)

## Type Declaration

### inner

> **inner**: (`value`) => `R`

#### Parameters

##### value

`T`

#### Returns

`R`

### isOptional

> **isOptional**: `true`
