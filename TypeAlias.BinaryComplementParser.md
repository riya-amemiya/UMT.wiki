[umt](../wiki/globals) / BinaryComplementParser

# Type Alias: BinaryComplementParser\<X\>

> **BinaryComplementParser**\<`X`\> = `X` *extends* `` `${infer L}${infer R}` `` ? `L` *extends* `"0"` ? `` `1${BinaryComplementParser<R>}` `` : `` `0${BinaryComplementParser<R>}` `` : `""`

Defined in: [types/logic/binaryComplement.ts:4](https://github.com/riya-amemiya/UMT/blob/6aa78bf7b3d7330021c33c4def64b51543828112/package/main/src/types/logic/binaryComplement.ts#L4)

## Type Parameters

### X

`X` *extends* `string`
