[umt](../wiki/globals) / never

# Function: never()

> **never**(`message?`): (`value`) => [`NeverReturnType`](../wiki/Interface.NeverReturnType) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`never`, `never`\>

Defined in: [Validate/never/core.ts:29](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Validate/never/core.ts#L29)

Creates a validator that always fails

## Parameters

### message?

`string`

Custom error message for validation failure

## Returns

(`value`) => [`NeverReturnType`](../wiki/Interface.NeverReturnType) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`never`, `never`\>

- Validator that always returns a failing result
