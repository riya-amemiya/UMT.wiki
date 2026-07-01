[umt](../wiki/globals) / every

# Function: every()

> **every**\<`T`\>(...`predicates`): (...`arguments_`) => `boolean`

Defined in: [Predicate/every.ts:15](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/Predicate/every.ts#L15)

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
