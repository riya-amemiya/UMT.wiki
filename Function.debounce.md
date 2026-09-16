[umt](../wiki/globals) / debounce

# Function: debounce()

> **debounce**\<`T`\>(`function_`, `wait`, `options?`): [`DebouncedFunction`](../wiki/Interface.DebouncedFunction)\<`T`\>

Defined in: [Function/debounce.ts:48](https://github.com/riya-amemiya/UMT/blob/2f97d2910a2484836a0fb7a399ca740049acca24/package/main/src/Function/debounce.ts#L48)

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
