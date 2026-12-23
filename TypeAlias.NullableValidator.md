[umt](../wiki/globals) / NullableValidator

# Type Alias: NullableValidator\<T, R\>

> **NullableValidator**\<`T`, `R`\> = ((`value`) => `R` \| [`NullReturn`](../wiki/Interface.NullReturn)) & `object`

Defined in: [Validate/object/nullable.ts:18](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/Validate/object/nullable.ts#L18)

Nullable validator augmented with a reference to the wrapped validator,
used by `required()` to reach optional layers below the nullable one

## Type Parameters

### T

`T`

The type of value the wrapped validator expects

### R

`R` *extends* `object`

The return type of the wrapped validator (preserved so the inner type tag flows through)

## Type Declaration

### inner

> **inner**: (`value`) => `R`

#### Parameters

##### value

`T`

#### Returns

`R`

### isNullable

> **isNullable**: `true`
