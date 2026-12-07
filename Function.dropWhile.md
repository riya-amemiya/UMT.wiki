[umt](../wiki/globals) / dropWhile

# Function: dropWhile()

> **dropWhile**\<`T`\>(`array`, `predicate`): `T`[]

Defined in: [Array/dropWhile.ts:9](https://github.com/riya-amemiya/UMT/blob/0eac3d1b40a96b7894a5cf294645cfc734c8a2e8/package/main/src/Array/dropWhile.ts#L9)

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
