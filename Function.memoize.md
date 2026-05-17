[umt](../wiki/globals) / memoize

# Function: memoize()

> **memoize**\<`A`, `R`, `K`\>(`function_`, `options?`): [`MemoizedFunction`](../wiki/Interface.MemoizedFunction)\<`A`, `R`, `K`\>

Defined in: [Function/memoize.ts:38](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Function/memoize.ts#L38)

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
```
