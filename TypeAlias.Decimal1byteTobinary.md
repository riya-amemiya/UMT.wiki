[umt](../wiki/globals) / Decimal1byteTobinary

# Type Alias: Decimal1byteTobinary\<X\>

> **Decimal1byteTobinary**\<`X`\> = `X` *extends* `"0"` ? `"00000000"` : `X` *extends* `"1"` ? `"00000001"` : `X` *extends* `"2"` ? `"00000010"` : `X` *extends* `"3"` ? `"00000011"` : `X` *extends* `"4"` ? `"00000100"` : `X` *extends* `"5"` ? `"00000101"` : `X` *extends* `"6"` ? `"00000110"` : `X` *extends* `"7"` ? `"00000111"` : `X` *extends* `"8"` ? `"00001000"` : `X` *extends* `"9"` ? `"00001001"` : ... *extends* ... ? ... : ...

Defined in: [types/logic/decimal1byteTobinary.ts:2](https://github.com/riya-amemiya/UMT/blob/976c1f6ca6c9a290714391d898e5e9de39f2781c/package/main/src/types/logic/decimal1byteTobinary.ts#L2)

## Type Parameters

### X

`X` *extends* `string`
