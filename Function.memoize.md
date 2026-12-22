[umt](../wiki/globals) / memoize

# Function: memoize()

> **memoize**\<`A`, `R`, `K`\>(`function_`, `options?`): [`MemoizedFunction`](../wiki/Interface.MemoizedFunction)\<`A`, `R`, `K`\>

Defined in: [Function/memoize.ts:54](https://github.com/riya-amemiya/UMT/blob/ea892470a83295d002587c5903d11fb4e5eddbcb/package/main/src/Function/memoize.ts#L54)

Creates a memoized version of the provided function. Results are
cached in a Map keyed by the first argument (or a custom resolver).

## Type Parameters

### A

`A` *extends* `unknown`[]

### R

`R`

### K

`K` = `unknown`

## Parameters

### function\_

(...`arguments_`) => `R`

The function to memoize.

### options?

[`MemoizeOptions`](../wiki/Interface.MemoizeOptions)\<`K`\> = `{}`

Configuration for cache behavior.

## Returns

[`MemoizedFunction`](../wiki/Interface.MemoizedFunction)\<`A`, `R`, `K`\>

The memoized function with an exposed cache property.

## Example

```typescript
const memoized = memoize((n: number) => n * 2);
memoized(5); // 10 (computed)
memoized(5); // 10 (cached)
memoized.cache.size; // 1

const timed = memoize((n: number) => n * 2, { ttl: 1000 });
timed(5); // 10 (computed)
timed(5); // 10 (cached until 1000 ms have passed)
```
