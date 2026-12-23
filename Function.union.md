[umt](../wiki/globals) / union

# Function: union()

> **union**\<`Vs`\>(...`validators`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`UnionExtractValidatedType`](../wiki/TypeAlias.UnionExtractValidatedType)\<`Vs`\[`number`\]\>\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`UnionExtractValidatedType`](../wiki/TypeAlias.UnionExtractValidatedType)\<`Vs`\[`number`\]\>, [`UnionExtractValidatedType`](../wiki/TypeAlias.UnionExtractValidatedType)\<`Vs`\[`number`\]\>\>

Defined in: [Validate/object/union.ts:27](https://github.com/riya-amemiya/UMT/blob/5c3c1c72f017b68d1682f61639cafd77d8f75e2e/package/main/src/Validate/object/union.ts#L27)

Creates a union validator that passes if any of the given validators pass

## Type Parameters

### Vs

`Vs` *extends* ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`unknown`\>)[]

## Parameters

### validators

...\[`...Vs[]`\]

Validator functions to compose as a union (logical OR)

## Returns

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`UnionExtractValidatedType`](../wiki/TypeAlias.UnionExtractValidatedType)\<`Vs`\[`number`\]\>\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`UnionExtractValidatedType`](../wiki/TypeAlias.UnionExtractValidatedType)\<`Vs`\[`number`\]\>, [`UnionExtractValidatedType`](../wiki/TypeAlias.UnionExtractValidatedType)\<`Vs`\[`number`\]\>\>

- Validator that checks if the value matches any of the validators
