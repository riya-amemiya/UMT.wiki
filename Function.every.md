[umt](../wiki/globals) / every

# Function: every()

> **every**\<`T`\>(...`predicates`): (...`arguments_`) => `boolean`

Defined in: [Predicate/every.ts:15](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Predicate/every.ts#L15)

Creates a predicate that returns true only when all given
predicates return true, using short-circuit evaluation

## Type Parameters

### T

`T` *extends* `unknown`[]

## Parameters

### predicates

...((...`arguments_`) => `boolean`)[]

The predicates to combine

## Returns

A combined predicate

(...`arguments_`) => `boolean`

## Example

```ts
const isPositiveEven = every(
  (n: number) => n > 0,
  (n: number) => n % 2 === 0,
);
isPositiveEven(4); // true
isPositiveEven(-2); // false
```
