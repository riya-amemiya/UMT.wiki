[umt](../wiki/globals) / fold

# Function: fold()

> **fold**\<`T`, `U`\>(`reducer`, `initialValue`): (`array`) => `U`

Defined in: [Pipe/fold.ts:10](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/Pipe/fold.ts#L10)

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
