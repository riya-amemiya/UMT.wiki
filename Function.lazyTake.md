[umt](../wiki/globals) / lazyTake

# Function: lazyTake()

> **lazyTake**\<`T`\>(`iterable`, `n`): `Generator`\<`T`, `void`, `undefined`\>

Defined in: [Iterator/lazyTake.ts:10](https://github.com/riya-amemiya/UMT/blob/d3c359ad4882fe28fbfd77dd023794bb7a3f90bf/package/main/src/Iterator/lazyTake.ts#L10)

Lazily takes the first n values from an iterable

## Type Parameters

### T

`T`

## Parameters

### iterable

`Iterable`\<`T`\>

The source iterable

### n

`number`

The number of values to take

## Returns

`Generator`\<`T`, `void`, `undefined`\>

A generator yielding at most n values

## Example

```ts
const first3 = lazyTake([1, 2, 3, 4, 5], 3);
[...first3]; // [1, 2, 3]
```
