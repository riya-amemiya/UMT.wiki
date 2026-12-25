[umt](../wiki/globals) / takeWhile

# Function: takeWhile()

> **takeWhile**\<`T`\>(`array`, `predicate`): `T`[]

Defined in: [Array/takeWhile.ts:9](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Array/takeWhile.ts#L9)

Returns the leading elements of an array while the predicate returns true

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

A new array of the leading elements that satisfy the predicate

## Example

```ts
takeWhile([1, 2, 3, 4, 1], (n) => n < 3); // [1, 2]
```
