[umt](../wiki/globals) / FormatNumberOptions

# Interface: FormatNumberOptions

Defined in: [Number/formatNumber.ts:4](https://github.com/riya-amemiya/UMT/blob/57cf8ae0a9746b1dc15ce08952efdc377c86abd8/package/main/src/Number/formatNumber.ts#L4)

Options for formatting a number.

## Properties

### currency?

> `optional` **currency?**: `string`

Defined in: [Number/formatNumber.ts:14](https://github.com/riya-amemiya/UMT/blob/57cf8ae0a9746b1dc15ce08952efdc377c86abd8/package/main/src/Number/formatNumber.ts#L14)

The currency code (required when style is "currency")

***

### locale?

> `optional` **locale?**: `string`

Defined in: [Number/formatNumber.ts:6](https://github.com/riya-amemiya/UMT/blob/57cf8ae0a9746b1dc15ce08952efdc377c86abd8/package/main/src/Number/formatNumber.ts#L6)

The locale to use for formatting (e.g., "en-US", "ja-JP")

***

### maximumFractionDigits?

> `optional` **maximumFractionDigits?**: `number`

Defined in: [Number/formatNumber.ts:10](https://github.com/riya-amemiya/UMT/blob/57cf8ae0a9746b1dc15ce08952efdc377c86abd8/package/main/src/Number/formatNumber.ts#L10)

Maximum number of fraction digits

***

### minimumFractionDigits?

> `optional` **minimumFractionDigits?**: `number`

Defined in: [Number/formatNumber.ts:8](https://github.com/riya-amemiya/UMT/blob/57cf8ae0a9746b1dc15ce08952efdc377c86abd8/package/main/src/Number/formatNumber.ts#L8)

Minimum number of fraction digits

***

### style?

> `optional` **style?**: `"decimal"` \| `"currency"` \| `"percent"`

Defined in: [Number/formatNumber.ts:12](https://github.com/riya-amemiya/UMT/blob/57cf8ae0a9746b1dc15ce08952efdc377c86abd8/package/main/src/Number/formatNumber.ts#L12)

The formatting style
