[umt](../wiki/globals) / Decimal1byteTobinary

# Type Alias: Decimal1byteTobinary\<X\>

> **Decimal1byteTobinary**\<`X`\> = `X` *extends* `"0"` ? `"00000000"` : `X` *extends* `"1"` ? `"00000001"` : `X` *extends* `"2"` ? `"00000010"` : `X` *extends* `"3"` ? `"00000011"` : `X` *extends* `"4"` ? `"00000100"` : `X` *extends* `"5"` ? `"00000101"` : `X` *extends* `"6"` ? `"00000110"` : `X` *extends* `"7"` ? `"00000111"` : `X` *extends* `"8"` ? `"00001000"` : `X` *extends* `"9"` ? `"00001001"` : ... *extends* ... ? ... : ...

Defined in: [types/logic/decimal1byteTobinary.ts:2](https://github.com/riya-amemiya/UMT/blob/7d8e5411dad49f806c3a3775ad8a230c335838b1/package/main/src/types/logic/decimal1byteTobinary.ts#L2)

## Type Parameters

### X

`X` *extends* `string`
