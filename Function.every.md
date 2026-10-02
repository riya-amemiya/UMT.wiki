[umt](../wiki/globals) / every

# Function: every()

> **every**\<`T`\>(...`predicates`): (...`arguments_`) => `boolean`

Defined in: [Predicate/every.ts:15](https://github.com/riya-amemiya/UMT/blob/73d4d578dd105d373c8d81a4f97bad8012cad158/package/main/src/Predicate/every.ts#L15)

Creates a predicate that returns true only when all given
predicates return true, using short-circuit evaluation

## Type Parameters

### T

`T` *extends* `unknown`[]

## Parameters

### predicates

...(...`arguments_`) => `boolean`[]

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
