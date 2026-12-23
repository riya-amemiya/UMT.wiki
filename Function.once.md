[umt](../wiki/globals) / once

# Function: once()

> **once**\<`A`, `R`\>(`function_`): (...`arguments_`) => `R`

Defined in: [Function/once.ts:18](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/Function/once.ts#L18)

Creates a function that is restricted to be called only once.
Subsequent calls return the result of the first invocation.

## Type Parameters

### A

`A` *extends* `unknown`[]

### R

`R`

## Parameters

### function\_

(...`arguments_`) => `R`

The function to restrict.

## Returns

A function that invokes the original only on its first call.

(...`arguments_`) => `R`

## Example

```typescript
const initialize = once(() => {
  console.log("initialized");
  return 42;
});
initialize(); // logs "initialized", returns 42
initialize(); // returns 42 (no log)
```
