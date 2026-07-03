[umt](../wiki/globals) / debounce

# Function: debounce()

> **debounce**\<`T`\>(`function_`, `wait`, `options?`): [`DebouncedFunction`](../wiki/Interface.DebouncedFunction)\<`T`\>

Defined in: [Function/debounce.ts:42](https://github.com/riya-amemiya/UMT/blob/b05a4a56f2f1fc1fff8b2bbdb1388e784fe011bd/package/main/src/Function/debounce.ts#L42)

Creates a debounced version of the provided function that delays
invoking it until after the specified wait time has elapsed since
the last time the debounced function was called.

## Type Parameters

### T

`T` *extends* (...`arguments_`) => `unknown`

## Parameters

### function\_

`T`

The function to debounce.

### wait

`number`

The number of milliseconds to delay.

### options?

[`DebounceOptions`](../wiki/Interface.DebounceOptions) = `{}`

Configuration for leading/trailing invocation.

## Returns

[`DebouncedFunction`](../wiki/Interface.DebouncedFunction)\<`T`\>

The debounced function with a cancel method.

## Example

```typescript
const debounced = debounce(() => console.log("called"), 300);
debounced();
debounced();
debounced.cancel();
```
