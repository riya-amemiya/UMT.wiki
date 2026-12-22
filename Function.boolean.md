[umt](../wiki/globals) / boolean

# Function: boolean()

> **boolean**(`message?`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`boolean`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`boolean`, `boolean`\>

Defined in: [Validate/boolean/core.ts:18](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/Validate/boolean/core.ts#L18)

Creates a boolean validator

## Parameters

### message?

`string`

Custom error message for type validation

## Returns

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`boolean`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`boolean`, `boolean`\>

- Validator function that checks if the value is a boolean
