[umt](../wiki/globals) / never

# Function: never()

> **never**(`message?`): ((`value`) => [`NeverReturnType`](../wiki/Interface.NeverReturnType)) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`never`, `never`\>

Defined in: [Validate/never/core.ts:29](https://github.com/riya-amemiya/UMT/blob/4ee74acd002409b7eafddddd8bbd0a4a6b772434/package/main/src/Validate/never/core.ts#L29)

Creates a validator that always fails

## Parameters

### message?

`string` = `""`

Custom error message for validation failure

## Returns

((`value`) => [`NeverReturnType`](../wiki/Interface.NeverReturnType)) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`never`, `never`\>

- Validator that always returns a failing result
