[umt](../wiki/globals) / throttleAsync

# Function: throttleAsync()

> **throttleAsync**\<`A`, `R`\>(`function_`, `wait`): [`ThrottledAsyncFunction`](../wiki/Interface.ThrottledAsyncFunction)\<`A`, `R`\>

Defined in: [Async/throttleAsync.ts:19](https://github.com/riya-amemiya/UMT/blob/d201eba5c46c36138d1b69b7289df84fd22e8806/package/main/src/Async/throttleAsync.ts#L19)

Creates a throttled async function. Coalesces concurrent calls within the
`wait` window so only one underlying invocation runs; all callers in the
window receive the same result.

## Type Parameters

### A

`A` *extends* `unknown`[]

Argument tuple type

### R

`R`

Resolved value type

## Parameters

### function\_

(...`arguments_`) => `Promise`\<`R`\>

Async function to throttle

### wait

`number`

Window length in milliseconds

## Returns

[`ThrottledAsyncFunction`](../wiki/Interface.ThrottledAsyncFunction)\<`A`, `R`\>

Throttled wrapper with cancel support

## Example

```ts
const fetchUser = throttleAsync(loadUser, 1000);
```
