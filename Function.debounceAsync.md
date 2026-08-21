[umt](../wiki/globals) / debounceAsync

# Function: debounceAsync()

> **debounceAsync**\<`A`, `R`\>(`function_`, `wait`): [`DebouncedAsyncFunction`](../wiki/Interface.DebouncedAsyncFunction)\<`A`, `R`\>

Defined in: [Async/debounceAsync.ts:19](https://github.com/riya-amemiya/UMT/blob/13cdbdab83f35340598f379d18c6293d3bf4b8f0/package/main/src/Async/debounceAsync.ts#L19)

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
