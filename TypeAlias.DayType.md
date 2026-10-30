[umt](../wiki/globals) / DayType

# Type Alias: DayType\<T\>

> **DayType**\<`T`\> = `T` *extends* `"02"` \| `"2"` ? \`$\{1 \| 2 \| 3 \| 4 \| 5 \| 6 \| 7 \| 8 \| 9\}\` \| \`$\{0\}$\{1 \| 2 \| 3 \| 4 \| 5 \| 6 \| 7 \| 8 \| 9\}\` \| \`$\{1\}$\{0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6 \| 7 \| 8 \| 9\}\` \| \`$\{2\}$\{0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6 \| 7 \| 8 \| 9\}\` : \`$\{1 \| 2 \| 3 \| 4 \| 5 \| 6 \| 7 \| 8 \| 9\}\` \| \`$\{0\}$\{1 \| 2 \| 3 \| 4 \| 5 \| 6 \| 7 \| 8 \| 9\}\` \| \`$\{1\}$\{0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6 \| 7 \| 8 \| 9\}\` \| \`$\{2\}$\{0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6 \| 7 \| 8 \| 9\}\` \| \`$\{3\}$\{T extends MonthsWithout31Days ? 0 : 0 \| 1\}\`

Defined in: [types/date/dayType.ts:3](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/types/date/dayType.ts#L3)

## Type Parameters

### T

`T` *extends* `string`
