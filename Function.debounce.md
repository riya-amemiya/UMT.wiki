[umt](../wiki/globals) / debounce

# Function: debounce()

> **debounce**\<`T`\>(`function_`, `wait`, `options?`): [`DebouncedFunction`](../wiki/Interface.DebouncedFunction)\<`T`\>

Defined in: [Function/debounce.ts:61](https://github.com/riya-amemiya/UMT/blob/67f4408b8ee095bb98f79c1c44db73b1c823c196/package/main/src/Function/debounce.ts#L61)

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

The debounced function with cancel, flush and pending methods.

## Example

```typescript
const debounced = debounce(() => console.log("called"), 300);
debounced();
debounced();
debounced.pending(); // true
debounced.flush(); // logs "called" immediately
debounced.pending(); // false
debounced();
debounced.cancel();
```
