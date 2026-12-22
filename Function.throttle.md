[umt](../wiki/globals) / throttle

# Function: throttle()

> **throttle**\<`T`\>(`function_`, `wait`): [`ThrottledFunction`](../wiki/Interface.ThrottledFunction)\<`T`\>

Defined in: [Function/throttle.ts:43](https://github.com/riya-amemiya/UMT/blob/a985209b9f4c455166ed560610280ddb47822cfb/package/main/src/Function/throttle.ts#L43)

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

The throttled function with cancel, flush and pending methods.

## Example

```typescript
const throttled = throttle(() => console.log("called"), 300);
throttled(); // logs "called"
throttled();
throttled.pending(); // true
throttled.flush(); // logs "called" immediately
throttled.pending(); // false
throttled();
throttled.cancel();
```
