[umt](../wiki/globals) / MemoizeOptions

# Interface: MemoizeOptions\<K\>

Defined in: [Function/memoize.ts:4](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/Function/memoize.ts#L4)

Options for the memoize function.

## Type Parameters

### K

`K`

## Properties

### maxSize?

> `optional` **maxSize?**: `number`

Defined in: [Function/memoize.ts:8](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/Function/memoize.ts#L8)

Maximum number of entries to store in the cache.

***

### resolver?

> `optional` **resolver?**: (...`arguments_`) => `K`

Defined in: [Function/memoize.ts:12](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/Function/memoize.ts#L12)

Custom function to generate cache keys from arguments.

#### Parameters

##### arguments\_

...`unknown`[]

#### Returns

`K`
