[umt](../wiki/globals) / union

# Function: union()

> **union**\<`Vs`\>(...`validators`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`ExtractValidatedType`\<`Vs`\[`number`\]\>\>

Defined in: [Validate/object/union.ts:14](https://github.com/riya-amemiya/UMT/blob/32d7a302f70218409a45b4e07eb17b8729670c17/package/main/src/Validate/object/union.ts#L14)

Creates a union validator that passes if any of the given validators pass

## Type Parameters

### Vs

`Vs` *extends* (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`unknown`\>[]

## Parameters

### validators

...\[`...Vs[]`\]

Validator functions to compose as a union (logical OR)

## Returns

- Validator that checks if the value matches any of the validators

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`ExtractValidatedType`\<`Vs`\[`number`\]\>\>
