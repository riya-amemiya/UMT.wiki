[umt](../wiki/globals) / Slice

# Type Alias: Slice\<S, Start, End, A\>

> **Slice**\<`S`, `Start`, `End`, `A`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `Start` *extends* `0` ? `End` *extends* `0` ? `A` : `Slice`\<`R`, `0`, [`Subtract`](../wiki/TypeAlias.Subtract)\<`End`, `1`\>, `` `${A}${F}` ``\> : `Slice`\<`R`, [`Subtract`](../wiki/TypeAlias.Subtract)\<`Start`, `1`\>, [`Subtract`](../wiki/TypeAlias.Subtract)\<`End`, `1`\>, `A`\> : `A`

Defined in: [types/logic/slice.ts:4](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/types/logic/slice.ts#L4)

## Type Parameters

### S

`S` *extends* `string`

### Start

`Start` *extends* `number`

### End

`End` *extends* `number`

### A

`A` *extends* `string` = `""`
