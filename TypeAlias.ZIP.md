[umt](../wiki/globals) / ZIP

# Type Alias: ZIP\<T, O\>

> **ZIP**\<`T`, `O`\> = `T` *extends* \[infer Head, `...(infer Tail)`\] ? `Head` *extends* `unknown`[] ? `ZIP`\<`Tail`, \[`...O`, `Head`\[`number`\]\]\> : `never` : `T` *extends* \[\] ? `O`[] : `T`

Defined in: [types/array/zip.ts:1](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/types/array/zip.ts#L1)

## Type Parameters

### T

`T`

### O

`O` *extends* `unknown`[] = \[\]
