[umt](../wiki/globals) / intersection

# Function: intersection()

> **intersection**\<`Vs`\>(...`validators`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`IntersectValidatedTypes`\<`Vs`\>\>

Defined in: [Validate/object/intersection.ts:33](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/object/intersection.ts#L33)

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

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`IntersectValidatedTypes`\<`Vs`\>\>
