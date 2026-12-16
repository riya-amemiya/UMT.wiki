[umt](../wiki/globals) / fold

# Function: fold()

> **fold**\<`T`, `U`\>(`reducer`, `initialValue`): (`array`) => `U`

Defined in: [Pipe/fold.ts:10](https://github.com/riya-amemiya/UMT/blob/10470cc0be8fb7d1f286ac98295eb6c8bfa08229/package/main/src/Pipe/fold.ts#L10)

Creates a pipe operator that reduces an array to a single value

## Type Parameters

### T

`T`

### U

`U`

## Parameters

### reducer

(`accumulator`, `value`, `index`) => `U`

The function that combines the accumulator with each element

### initialValue

`U`

The initial accumulator value

## Returns

An operator that returns the accumulated value

(`array`) => `U`

## Example

```ts
pipe([1, 2, 3], fold((sum, x) => sum + x, 0)); // 6
```
