[umt](../wiki/globals) / ZIP

# Type Alias: ZIP\<T, O\>

> **ZIP**\<`T`, `O`\> = `T` *extends* \[infer Head, `...(infer Tail)`\] ? `Head` *extends* `unknown`[] ? `ZIP`\<`Tail`, \[`...O`, `Head`\[`number`\]\]\> : `never` : `T` *extends* \[\] ? `O`[] : `T`

Defined in: [types/array/zip.ts:1](https://github.com/riya-amemiya/UMT/blob/7bdb24984498750dbf71ae5d5b8be21cd4bd9035/package/main/src/types/array/zip.ts#L1)

## Type Parameters

### T

`T`

### O

`O` *extends* `unknown`[] = \[\]
