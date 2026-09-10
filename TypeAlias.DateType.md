[umt](../wiki/globals) / DateType

# Type Alias: DateType\<T\>

> **DateType**\<`T`\> = \`$\{number\}-$\{T \| ConvertMonTypeZero\<T\>\}-$\{T extends MonTypeNoZero ? DayType\<T\> : T extends MonTypeInt ? DayTypeInt\<T\> : never\}\` \| \`$\{number\}/$\{T \| ConvertMonTypeZero\<T\>\}/$\{T extends MonTypeNoZero ? DayType\<T\> : T extends MonTypeInt ? DayTypeInt\<T\> : never\}\` \| \`$\{number\}:$\{T \| ConvertMonTypeZero\<T\>\}:$\{T extends MonTypeNoZero ? DayType\<T\> : T extends MonTypeInt ? DayTypeInt\<T\> : never\}\`

Defined in: [types/date/dateType.ts:7](https://github.com/riya-amemiya/UMT/blob/877af40522930b2d3e74699a575a3dc4b2113bd7/package/main/src/types/date/dateType.ts#L7)

## Type Parameters

### T

`T` *extends* [`MonTypeNoZero`](../wiki/TypeAlias.MonTypeNoZero) \| [`MonTypeInt`](../wiki/TypeAlias.MonTypeInt)
