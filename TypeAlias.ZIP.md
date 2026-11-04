[umt](../wiki/globals) / ZIP

# Type Alias: ZIP\<T, O\>

> **ZIP**\<`T`, `O`\> = `T` *extends* \[infer Head, `...(infer Tail)`\] ? `Head` *extends* `unknown`[] ? `ZIP`\<`Tail`, \[`...O`, `Head`\[`number`\]\]\> : `never` : `T` *extends* \[\] ? `O`[] : `T`

Defined in: [types/array/zip.ts:1](https://github.com/riya-amemiya/UMT/blob/03e8174cda917a11c0b60e86426f3b6f68f71f23/package/main/src/types/array/zip.ts#L1)

## Type Parameters

### T

`T`

### O

`O` *extends* `unknown`[] = \[\]
