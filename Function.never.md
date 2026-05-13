[umt](../wiki/globals) / never

# Function: never()

> **never**(`message?`): (`value`) => [`NeverReturnType`](../wiki/Interface.NeverReturnType)

Defined in: [Validate/never/core.ts:25](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/never/core.ts#L25)

Creates a validator that always fails

## Parameters

### message?

`string`

Custom error message for validation failure

## Returns

- Validator that always returns a failing result

(`value`) => [`NeverReturnType`](../wiki/Interface.NeverReturnType)
