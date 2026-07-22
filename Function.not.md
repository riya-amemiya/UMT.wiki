[umt](../wiki/globals) / not

# Function: not()

> **not**\<`T`\>(`function_`): (...`arguments_`) => `boolean`

Defined in: [Predicate/not.ts:11](https://github.com/riya-amemiya/UMT/blob/a160d05eeef70c7ac2dcd62189e7bf0a95cc6ea8/package/main/src/Predicate/not.ts#L11)

Creates a predicate that negates the given predicate

## Type Parameters

### T

`T` *extends* `unknown`[]

## Parameters

### function\_

(...`arguments_`) => `boolean`

The predicate to negate

## Returns

A new predicate that returns the opposite

(...`arguments_`) => `boolean`

## Example

```ts
const isEven = (n: number) => n % 2 === 0;
const isOdd = not(isEven);
isOdd(3); // true
```
