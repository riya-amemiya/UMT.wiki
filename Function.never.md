[umt](../wiki/globals) / never

# Function: never()

> **never**(`message?`): (`value`) => [`NeverReturnType`](../wiki/Interface.NeverReturnType)

Defined in: [Validate/never/core.ts:25](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/never/core.ts#L25)

Creates a validator that always fails

## Parameters

### message?

`string`

Custom error message for validation failure

## Returns

- Validator that always returns a failing result

(`value`) => [`NeverReturnType`](../wiki/Interface.NeverReturnType)
