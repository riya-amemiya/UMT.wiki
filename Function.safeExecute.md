[umt](../wiki/globals) / safeExecute

# Function: safeExecute()

> **safeExecute**\<`V`, `E`\>(`callback`): [`Result`](../wiki/TypeAlias.Result)\<`V`, `E`\>

Defined in: [Error/safeExecute.ts:53](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Error/safeExecute.ts#L53)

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
