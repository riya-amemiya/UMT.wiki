[umt](../wiki/globals) / partition

# Function: partition()

> **partition**\<`T`\>(`array`, `predicate`): \[`T`[], `T`[]\]

Defined in: [Array/partition.ts:9](https://github.com/riya-amemiya/UMT/blob/cb8f66cd65eec3e907d2e1df26a79a76ed9c5e5b/package/main/src/Array/partition.ts#L9)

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
