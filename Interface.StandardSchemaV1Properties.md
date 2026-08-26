[umt](../wiki/globals) / StandardSchemaV1Properties

# Interface: StandardSchemaV1Properties\<Input, Output\>

Defined in: [Validate/standardSchema.ts:27](https://github.com/riya-amemiya/UMT/blob/d04bbb1e9ed67780586a0cc9693c967c3747126d/package/main/src/Validate/standardSchema.ts#L27)

The Standard Schema V1 properties interface.

## Type Parameters

### Input

`Input` = `unknown`

### Output

`Output` = `Input`

## Properties

### types?

> `readonly` `optional` **types?**: [`StandardSchemaV1Types`](../wiki/Interface.StandardSchemaV1Types)\<`Input`, `Output`\>

Defined in: [Validate/standardSchema.ts:45](https://github.com/riya-amemiya/UMT/blob/d04bbb1e9ed67780586a0cc9693c967c3747126d/package/main/src/Validate/standardSchema.ts#L45)

Inferred types associated with the schema.

***

### validate

> `readonly` **validate**: (`value`) => [`StandardSchemaV1Result`](../wiki/TypeAlias.StandardSchemaV1Result)\<`Output`\> \| `Promise`\<[`StandardSchemaV1Result`](../wiki/TypeAlias.StandardSchemaV1Result)\<`Output`\>\>

Defined in: [Validate/standardSchema.ts:39](https://github.com/riya-amemiya/UMT/blob/d04bbb1e9ed67780586a0cc9693c967c3747126d/package/main/src/Validate/standardSchema.ts#L39)

Validates unknown input values.

#### Parameters

##### value

`unknown`

#### Returns

[`StandardSchemaV1Result`](../wiki/TypeAlias.StandardSchemaV1Result)\<`Output`\> \| `Promise`\<[`StandardSchemaV1Result`](../wiki/TypeAlias.StandardSchemaV1Result)\<`Output`\>\>

***

### vendor

> `readonly` **vendor**: `string`

Defined in: [Validate/standardSchema.ts:35](https://github.com/riya-amemiya/UMT/blob/d04bbb1e9ed67780586a0cc9693c967c3747126d/package/main/src/Validate/standardSchema.ts#L35)

The vendor name of the schema library.

***

### version

> `readonly` **version**: `1`

Defined in: [Validate/standardSchema.ts:31](https://github.com/riya-amemiya/UMT/blob/d04bbb1e9ed67780586a0cc9693c967c3747126d/package/main/src/Validate/standardSchema.ts#L31)

The version number of the standard.
