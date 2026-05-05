[umt](../wiki/globals) / intersection

# Function: intersection()

> **intersection**\<`Vs`\>(...`validators`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<`ExtractValidatedType`\<`Vs`\[`number`\]\>\>\>

Defined in: [Validate/object/intersection.ts:22](https://github.com/riya-amemiya/UMT/blob/47269c6ca3ed1bd79671aaa8d7210bbbde2d4b22/package/main/src/Validate/object/intersection.ts#L22)

Creates an intersection validator that passes only if all given validators pass

## Type Parameters

### Vs

`Vs` *extends* (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`unknown`\>[]

## Parameters

### validators

...\[`...Vs[]`\]

Validator functions to compose as an intersection (logical AND)

## Returns

- Validator that checks if the value matches all validators

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<`ExtractValidatedType`\<`Vs`\[`number`\]\>\>\>
