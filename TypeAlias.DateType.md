[umt](../wiki/globals) / DateType

# Type Alias: DateType\<T\>

> **DateType**\<`T`\> = \`$\{number\}-$\{T \| ConvertMonTypeZero\<T\>\}-$\{T extends MonTypeNoZero ? DayType\<T\> : T extends MonTypeInt ? DayTypeInt\<T\> : never\}\` \| \`$\{number\}/$\{T \| ConvertMonTypeZero\<T\>\}/$\{T extends MonTypeNoZero ? DayType\<T\> : T extends MonTypeInt ? DayTypeInt\<T\> : never\}\` \| \`$\{number\}:$\{T \| ConvertMonTypeZero\<T\>\}:$\{T extends MonTypeNoZero ? DayType\<T\> : T extends MonTypeInt ? DayTypeInt\<T\> : never\}\`

Defined in: [types/date/dateType.ts:7](https://github.com/riya-amemiya/UMT/blob/fd6eb71770f4fac04ee5e76bd6616d578e0a53f5/package/main/src/types/date/dateType.ts#L7)

## Type Parameters

### T

`T` *extends* [`MonTypeNoZero`](../wiki/TypeAlias.MonTypeNoZero) \| [`MonTypeInt`](../wiki/TypeAlias.MonTypeInt)
