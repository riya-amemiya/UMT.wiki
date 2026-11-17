[umt](../wiki/globals) / dropWhile

# Function: dropWhile()

> **dropWhile**\<`T`\>(`array`, `predicate`): `T`[]

Defined in: [Array/dropWhile.ts:9](https://github.com/riya-amemiya/UMT/blob/e78a77e666ff7db4c0a1a0ab5f9d5b192050f484/package/main/src/Array/dropWhile.ts#L9)

Removes the leading elements of an array while the predicate returns true

## Type Parameters

### T

`T`

## Parameters

### array

`T`[]

The array to scan

### predicate

(`value`, `index`, `array`) => `boolean`

Function evaluated for each element until it first returns false

## Returns

`T`[]

A new array starting at the first element that fails the predicate

## Example

```ts
dropWhile([1, 2, 3, 4, 1], (n) => n < 3); // [3, 4, 1]
```
