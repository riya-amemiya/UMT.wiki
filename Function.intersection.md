[umt](../wiki/globals) / intersection

# Function: intersection()

> **intersection**\<`Vs`\>(...`validators`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`IntersectValidatedTypes`](../wiki/TypeAlias.IntersectValidatedTypes)\<`Vs`\>\>

Defined in: [Validate/object/intersection.ts:35](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Validate/object/intersection.ts#L35)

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

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`IntersectValidatedTypes`](../wiki/TypeAlias.IntersectValidatedTypes)\<`Vs`\>\>
