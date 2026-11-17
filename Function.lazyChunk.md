[umt](../wiki/globals) / lazyChunk

# Function: lazyChunk()

> **lazyChunk**\<`T`\>(`iterable`, `size`): `Generator`\<`T`[], `void`, `undefined`\>

Defined in: [Iterator/lazyChunk.ts:11](https://github.com/riya-amemiya/UMT/blob/d3594f4b9ac0ae4412578532c0a7ca60b78184d7/package/main/src/Iterator/lazyChunk.ts#L11)

Lazily groups values from an iterable into arrays of the given size
The last chunk holds the remaining values and may be shorter than size.

## Type Parameters

### T

`T`

## Parameters

### iterable

`Iterable`\<`T`\>

The source iterable

### size

`number`

The number of values in each chunk

## Returns

`Generator`\<`T`[], `void`, `undefined`\>

A generator yielding chunks

## Example

```ts
const chunks = lazyChunk([1, 2, 3, 4, 5], 2);
[...chunks]; // [[1, 2], [3, 4], [5]]
```
