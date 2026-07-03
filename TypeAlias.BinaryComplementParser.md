[umt](../wiki/globals) / BinaryComplementParser

# Type Alias: BinaryComplementParser\<X\>

> **BinaryComplementParser**\<`X`\> = `X` *extends* `` `${infer L}${infer R}` `` ? `L` *extends* `"0"` ? `` `1${BinaryComplementParser<R>}` `` : `` `0${BinaryComplementParser<R>}` `` : `""`

Defined in: [types/logic/binaryComplement.ts:4](https://github.com/riya-amemiya/UMT/blob/b05a4a56f2f1fc1fff8b2bbdb1388e784fe011bd/package/main/src/types/logic/binaryComplement.ts#L4)

## Type Parameters

### X

`X` *extends* `string`
