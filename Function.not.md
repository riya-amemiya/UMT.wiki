[umt](../wiki/globals) / not

# Function: not()

> **not**\<`T`\>(`function_`): (...`arguments_`) => `boolean`

Defined in: [Predicate/not.ts:11](https://github.com/riya-amemiya/UMT/blob/1c4ef6bc3b51337cb5e090e135ddbca31e7ce8ee/package/main/src/Predicate/not.ts#L11)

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
