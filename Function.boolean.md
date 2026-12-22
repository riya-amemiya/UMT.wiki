[umt](../wiki/globals) / boolean

# Function: boolean()

> **boolean**(`message?`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`boolean`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`boolean`, `boolean`\>

Defined in: [Validate/boolean/core.ts:18](https://github.com/riya-amemiya/UMT/blob/9fd97def257a61ae244a6e1c885ed12a538e135e/package/main/src/Validate/boolean/core.ts#L18)

Creates a boolean validator

## Parameters

### message?

`string`

Custom error message for type validation

## Returns

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`boolean`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`boolean`, `boolean`\>

- Validator function that checks if the value is a boolean
