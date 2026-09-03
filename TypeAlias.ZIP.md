[umt](../wiki/globals) / ZIP

# Type Alias: ZIP\<T, O\>

> **ZIP**\<`T`, `O`\> = `T` *extends* \[infer Head, `...(infer Tail)`\] ? `Head` *extends* `unknown`[] ? `ZIP`\<`Tail`, \[`...O`, `Head`\[`number`\]\]\> : `never` : `T` *extends* \[\] ? `O`[] : `T`

Defined in: [types/array/zip.ts:1](https://github.com/riya-amemiya/UMT/blob/515c04a267a613cda532de0000f7fc9772ec81f2/package/main/src/types/array/zip.ts#L1)

## Type Parameters

### T

`T`

### O

`O` *extends* `unknown`[] = \[\]
