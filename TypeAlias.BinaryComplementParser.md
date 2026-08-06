[umt](../wiki/globals) / BinaryComplementParser

# Type Alias: BinaryComplementParser\<X\>

> **BinaryComplementParser**\<`X`\> = `X` *extends* `` `${infer L}${infer R}` `` ? `L` *extends* `"0"` ? `` `1${BinaryComplementParser<R>}` `` : `` `0${BinaryComplementParser<R>}` `` : `""`

Defined in: [types/logic/binaryComplement.ts:4](https://github.com/riya-amemiya/UMT/blob/a733931a5b4b6346dbf7f0d688ee4d1d8a254bcf/package/main/src/types/logic/binaryComplement.ts#L4)

## Type Parameters

### X

`X` *extends* `string`
