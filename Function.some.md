[umt](../wiki/globals) / some

# Function: some()

> **some**\<`T`\>(...`predicates`): (...`arguments_`) => `boolean`

Defined in: [Predicate/some.ts:16](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/Predicate/some.ts#L16)

Creates a predicate that returns true when at least one of
the given predicates returns true, using short-circuit evaluation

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
const isZeroOrNegative = some(
  (n: number) => n === 0,
  (n: number) => n < 0,
);
isZeroOrNegative(0); // true
isZeroOrNegative(-1); // true
isZeroOrNegative(1); // false
```
