[umt](../wiki/globals) / never

# Function: never()

> **never**(`message?`): (`value`) => [`NeverReturnType`](../wiki/Interface.NeverReturnType) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`never`, `never`\>

Defined in: [Validate/never/core.ts:29](https://github.com/riya-amemiya/UMT/blob/4c1cad56a6078986aa292281dff4c4b0b729faa8/package/main/src/Validate/never/core.ts#L29)

Creates a validator that always fails

## Parameters

### message?

`string`

Custom error message for validation failure

## Returns

(`value`) => [`NeverReturnType`](../wiki/Interface.NeverReturnType) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`never`, `never`\>

- Validator that always returns a failing result
