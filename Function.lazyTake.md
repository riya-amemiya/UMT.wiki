[umt](../wiki/globals) / lazyTake

# Function: lazyTake()

> **lazyTake**\<`T`\>(`iterable`, `n`): `Generator`\<`T`, `void`, `undefined`\>

Defined in: [Iterator/lazyTake.ts:10](https://github.com/riya-amemiya/UMT/blob/3de0ccafd073619618fe6c856f898d4663886442/package/main/src/Iterator/lazyTake.ts#L10)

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
