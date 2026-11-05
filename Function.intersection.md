[umt](../wiki/globals) / intersection

# Function: intersection()

> **intersection**\<`Vs`\>(...`validators`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`IntersectValidatedTypes`](../wiki/TypeAlias.IntersectValidatedTypes)\<`Vs`\>\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`IntersectValidatedTypes`](../wiki/TypeAlias.IntersectValidatedTypes)\<`Vs`\>, [`IntersectValidatedTypes`](../wiki/TypeAlias.IntersectValidatedTypes)\<`Vs`\>\>

Defined in: [Validate/object/intersection.ts:39](https://github.com/riya-amemiya/UMT/blob/765f4bd7831470d816c3988a7d8c267ad1c3fde6/package/main/src/Validate/object/intersection.ts#L39)

Creates an intersection validator that passes only if all given validators pass

## Type Parameters

### Vs

`Vs` *extends* ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`unknown`\>)[]

## Parameters

### validators

...\[`...Vs[]`\]

Validator functions to compose as an intersection (logical AND)

## Returns

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`IntersectValidatedTypes`](../wiki/TypeAlias.IntersectValidatedTypes)\<`Vs`\>\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`IntersectValidatedTypes`](../wiki/TypeAlias.IntersectValidatedTypes)\<`Vs`\>, [`IntersectValidatedTypes`](../wiki/TypeAlias.IntersectValidatedTypes)\<`Vs`\>\>

- Validator that checks if the value matches all validators
