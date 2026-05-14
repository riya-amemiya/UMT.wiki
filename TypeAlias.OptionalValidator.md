[umt](../wiki/globals) / OptionalValidator

# Type Alias: OptionalValidator\<T, R\>

> **OptionalValidator**\<`T`, `R`\> = (`value?`) => `R` \| [`UndefinedReturn`](../wiki/Interface.UndefinedReturn) & `object`

Defined in: [Validate/object/optional.ts:13](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Validate/object/optional.ts#L13)

Optional validator augmented with a reference to the wrapped validator,
used by `required()` to unwrap optional layers when rebuilding a shape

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

## Type Parameters

### T

`T`

The type of value the wrapped validator expects

### R

`R` *extends* `object` = \{ `message`: `string`; `type`: `unknown`; `validate`: `boolean`; \}

The return type of the wrapped validator (preserved so the inner type tag flows through)
