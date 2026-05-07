[umt](../wiki/globals) / union

# Function: union()

> **union**\<`Vs`\>(...`validators`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`ExtractValidatedType`\<`Vs`\[`number`\]\>\>

Defined in: [Validate/object/union.ts:21](https://github.com/riya-amemiya/UMT/blob/c3647caa8434cf83f7679e81e83af0acd822f136/package/main/src/Validate/object/union.ts#L21)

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
