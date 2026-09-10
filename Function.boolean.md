[umt](../wiki/globals) / boolean

# Function: boolean()

> **boolean**(`message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`boolean`\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`boolean`, `boolean`\>

Defined in: [Validate/boolean/core.ts:18](https://github.com/riya-amemiya/UMT/blob/877af40522930b2d3e74699a575a3dc4b2113bd7/package/main/src/Validate/boolean/core.ts#L18)

Creates a boolean validator

## Parameters

### message?

`string`

Custom error message for type validation

## Returns

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`boolean`\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`boolean`, `boolean`\>

- Validator function that checks if the value is a boolean
