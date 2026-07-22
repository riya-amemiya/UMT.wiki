[umt](../wiki/globals) / StandardSchemaV1Properties

# Interface: StandardSchemaV1Properties\<Input, Output\>

Defined in: [Validate/standardSchema.ts:23](https://github.com/riya-amemiya/UMT/blob/a160d05eeef70c7ac2dcd62189e7bf0a95cc6ea8/package/main/src/Validate/standardSchema.ts#L23)

The Standard Schema V1 properties interface.

## Type Parameters

### Input

`Input` = `unknown`

### Output

`Output` = `Input`

## Properties

### types?

> `readonly` `optional` **types?**: [`StandardSchemaV1Types`](../wiki/Interface.StandardSchemaV1Types)\<`Input`, `Output`\>

Defined in: [Validate/standardSchema.ts:33](https://github.com/riya-amemiya/UMT/blob/a160d05eeef70c7ac2dcd62189e7bf0a95cc6ea8/package/main/src/Validate/standardSchema.ts#L33)

Inferred types associated with the schema.

***

### validate

> `readonly` **validate**: (`value`) => [`StandardSchemaV1Result`](../wiki/TypeAlias.StandardSchemaV1Result)\<`Output`\> \| `Promise`\<[`StandardSchemaV1Result`](../wiki/TypeAlias.StandardSchemaV1Result)\<`Output`\>\>

Defined in: [Validate/standardSchema.ts:29](https://github.com/riya-amemiya/UMT/blob/a160d05eeef70c7ac2dcd62189e7bf0a95cc6ea8/package/main/src/Validate/standardSchema.ts#L29)

Validates unknown input values.

#### Parameters

##### value

`unknown`

#### Returns

[`StandardSchemaV1Result`](../wiki/TypeAlias.StandardSchemaV1Result)\<`Output`\> \| `Promise`\<[`StandardSchemaV1Result`](../wiki/TypeAlias.StandardSchemaV1Result)\<`Output`\>\>

***

### vendor

> `readonly` **vendor**: `string`

Defined in: [Validate/standardSchema.ts:27](https://github.com/riya-amemiya/UMT/blob/a160d05eeef70c7ac2dcd62189e7bf0a95cc6ea8/package/main/src/Validate/standardSchema.ts#L27)

The vendor name of the schema library.

***

### version

> `readonly` **version**: `1`

Defined in: [Validate/standardSchema.ts:25](https://github.com/riya-amemiya/UMT/blob/a160d05eeef70c7ac2dcd62189e7bf0a95cc6ea8/package/main/src/Validate/standardSchema.ts#L25)

The version number of the standard.
