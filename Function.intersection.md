[umt](../wiki/globals) / intersection

# Function: intersection()

> **intersection**\<`Vs`\>(...`validators`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<`ExtractValidatedType`\<`Vs`\[`number`\]\>\>\>

Defined in: [Validate/object/intersection.ts:15](https://github.com/riya-amemiya/UMT/blob/1e3b7ccc3e61eab28cca07c6791367f9292cb982/package/main/src/Validate/object/intersection.ts#L15)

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
