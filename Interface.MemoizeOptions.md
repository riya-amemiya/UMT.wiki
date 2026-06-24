[umt](../wiki/globals) / MemoizeOptions

# Interface: MemoizeOptions\<K\>

Defined in: [Function/memoize.ts:4](https://github.com/riya-amemiya/UMT/blob/ea30b3bf6853969e1f5df4f712e264883098f611/package/main/src/Function/memoize.ts#L4)

Options for the memoize function.

## Type Parameters

### K

`K`

## Properties

### maxSize?

> `optional` **maxSize?**: `number`

Defined in: [Function/memoize.ts:6](https://github.com/riya-amemiya/UMT/blob/ea30b3bf6853969e1f5df4f712e264883098f611/package/main/src/Function/memoize.ts#L6)

Maximum number of entries to store in the cache.

***

### resolver?

> `optional` **resolver?**: (...`arguments_`) => `K`

Defined in: [Function/memoize.ts:8](https://github.com/riya-amemiya/UMT/blob/ea30b3bf6853969e1f5df4f712e264883098f611/package/main/src/Function/memoize.ts#L8)

Custom function to generate cache keys from arguments.

#### Parameters

##### arguments\_

...`unknown`[]

#### Returns

`K`
