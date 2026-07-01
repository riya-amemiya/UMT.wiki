[umt](../wiki/globals) / debounceAsync

# Function: debounceAsync()

> **debounceAsync**\<`A`, `R`\>(`function_`, `wait`): [`DebouncedAsyncFunction`](../wiki/Interface.DebouncedAsyncFunction)\<`A`, `R`\>

Defined in: [Async/debounceAsync.ts:19](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/Async/debounceAsync.ts#L19)

Creates a debounced async function. Subsequent calls within `wait` ms reset
the timer and share a single resolution; the latest arguments win.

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

Async function to debounce

### wait

`number`

Debounce window in milliseconds

## Returns

[`DebouncedAsyncFunction`](../wiki/Interface.DebouncedAsyncFunction)\<`A`, `R`\>

Debounced wrapper with cancel support

## Example

```ts
const search = debounceAsync(query, 300);
await search("foo");
```
