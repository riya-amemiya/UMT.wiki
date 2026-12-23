[umt](../wiki/globals) / partition

# Function: partition()

> **partition**\<`T`\>(`array`, `predicate`): \[`T`[], `T`[]\]

Defined in: [Array/partition.ts:9](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/Array/partition.ts#L9)

Splits an array into two arrays based on a predicate

## Type Parameters

### T

`T`

## Parameters

### array

`T`[]

The array to partition

### predicate

(`value`, `index`, `array`) => `boolean`

Function returning true for elements that go into the first array

## Returns

\[`T`[], `T`[]\]

A tuple of [pass, fail] arrays

## Example

```ts
partition([1, 2, 3, 4], (n) => n % 2 === 0); // [[2, 4], [1, 3]]
```
