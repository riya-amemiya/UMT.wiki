[umt](../wiki/globals) / OptionalValidator

# Type Alias: OptionalValidator\<T, R\>

> **OptionalValidator**\<`T`, `R`\> = ((`value?`) => `R` \| [`UndefinedReturn`](../wiki/Interface.UndefinedReturn)) & `object`

Defined in: [Validate/object/optional.ts:18](https://github.com/riya-amemiya/UMT/blob/8d7532038f8233f6a8dadfbd6d608404c2d720ee/package/main/src/Validate/object/optional.ts#L18)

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
