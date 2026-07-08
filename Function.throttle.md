[umt](../wiki/globals) / throttle

# Function: throttle()

> **throttle**\<`T`\>(`function_`, `wait`): [`ThrottledFunction`](../wiki/Interface.ThrottledFunction)\<`T`\>

Defined in: [Function/throttle.ts:28](https://github.com/riya-amemiya/UMT/blob/d2859020c364fb4c864914d645d0d7446bd96b48/package/main/src/Function/throttle.ts#L28)

Creates a throttled version of the provided function that only
invokes it at most once per the specified wait period.

## Type Parameters

### T

`T` *extends* (...`arguments_`) => `unknown`

## Parameters

### function\_

`T`

The function to throttle.

### wait

`number`

The minimum time between invocations in milliseconds.

## Returns

[`ThrottledFunction`](../wiki/Interface.ThrottledFunction)\<`T`\>

The throttled function with a cancel method.

## Example

```typescript
const throttled = throttle(() => console.log("called"), 300);
throttled();
throttled();
throttled.cancel();
```
