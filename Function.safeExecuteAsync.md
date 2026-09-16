[umt](../wiki/globals) / safeExecuteAsync

# Function: safeExecuteAsync()

> **safeExecuteAsync**\<`V`, `E`\>(`callback`): `Promise`\<[`Result`](../wiki/TypeAlias.Result)\<`V`, `E`\>\>

Defined in: [Error/safeExecuteAsync.ts:18](https://github.com/riya-amemiya/UMT/blob/2f97d2910a2484836a0fb7a399ca740049acca24/package/main/src/Error/safeExecuteAsync.ts#L18)

Safely executes an async callback and returns a Result type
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

() => `V` \| `Promise`\<`V`\>

The async (or sync) function to execute safely

## Returns

`Promise`\<[`Result`](../wiki/TypeAlias.Result)\<`V`, `E`\>\>

A Promise of a Result containing either the value or the error

## Example

```ts
await safeExecuteAsync(async () => 42);
// { type: "success", value: 42 }
```
