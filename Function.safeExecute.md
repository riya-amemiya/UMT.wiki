[umt](../wiki/globals) / safeExecute

# Function: safeExecute()

> **safeExecute**\<`V`, `E`\>(`callback`): [`Result`](../wiki/TypeAlias.Result)\<`V`, `E`\>

Defined in: [Error/safeExecute.ts:53](https://github.com/riya-amemiya/UMT/blob/cb8f66cd65eec3e907d2e1df26a79a76ed9c5e5b/package/main/src/Error/safeExecute.ts#L53)

Safely executes a callback function and returns a Result type
Catches any errors and wraps them in a Result type

## Type Parameters

### V

`V`

The type of the success value

### E

`E` = `Error`

The type of the error (defaults to Error)

## Parameters

### callback

() => `V`

The function to execute safely

## Returns

[`Result`](../wiki/TypeAlias.Result)\<`V`, `E`\>

A Result containing either the successful value or the caught error
