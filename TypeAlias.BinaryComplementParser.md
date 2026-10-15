[umt](../wiki/globals) / BinaryComplementParser

# Type Alias: BinaryComplementParser\<X\>

> **BinaryComplementParser**\<`X`\> = `X` *extends* `` `${infer L}${infer R}` `` ? `L` *extends* `"0"` ? `` `1${BinaryComplementParser<R>}` `` : `` `0${BinaryComplementParser<R>}` `` : `""`

Defined in: [types/logic/binaryComplement.ts:4](https://github.com/riya-amemiya/UMT/blob/d172fe68207ab5408da850e2e28691d25d1df603/package/main/src/types/logic/binaryComplement.ts#L4)

## Type Parameters

### X

`X` *extends* `string`
