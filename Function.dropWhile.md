[umt](../wiki/globals) / dropWhile

# Function: dropWhile()

> **dropWhile**\<`T`\>(`array`, `predicate`): `T`[]

Defined in: [Array/dropWhile.ts:9](https://github.com/riya-amemiya/UMT/blob/1c4ef6bc3b51337cb5e090e135ddbca31e7ce8ee/package/main/src/Array/dropWhile.ts#L9)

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
