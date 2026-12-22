[umt](../wiki/globals) / FormatNumberOptions

# Interface: FormatNumberOptions

Defined in: [Number/formatNumber.ts:4](https://github.com/riya-amemiya/UMT/blob/d201eba5c46c36138d1b69b7289df84fd22e8806/package/main/src/Number/formatNumber.ts#L4)

Options for formatting a number.

## Properties

### currency?

> `optional` **currency?**: `string`

Defined in: [Number/formatNumber.ts:24](https://github.com/riya-amemiya/UMT/blob/d201eba5c46c36138d1b69b7289df84fd22e8806/package/main/src/Number/formatNumber.ts#L24)

The currency code (required when style is "currency")

***

### locale?

> `optional` **locale?**: `string`

Defined in: [Number/formatNumber.ts:8](https://github.com/riya-amemiya/UMT/blob/d201eba5c46c36138d1b69b7289df84fd22e8806/package/main/src/Number/formatNumber.ts#L8)

The locale to use for formatting (e.g., "en-US", "ja-JP")

***

### maximumFractionDigits?

> `optional` **maximumFractionDigits?**: `number`

Defined in: [Number/formatNumber.ts:16](https://github.com/riya-amemiya/UMT/blob/d201eba5c46c36138d1b69b7289df84fd22e8806/package/main/src/Number/formatNumber.ts#L16)

Maximum number of fraction digits

***

### minimumFractionDigits?

> `optional` **minimumFractionDigits?**: `number`

Defined in: [Number/formatNumber.ts:12](https://github.com/riya-amemiya/UMT/blob/d201eba5c46c36138d1b69b7289df84fd22e8806/package/main/src/Number/formatNumber.ts#L12)

Minimum number of fraction digits

***

### style?

> `optional` **style?**: `"decimal"` \| `"currency"` \| `"percent"`

Defined in: [Number/formatNumber.ts:20](https://github.com/riya-amemiya/UMT/blob/d201eba5c46c36138d1b69b7289df84fd22e8806/package/main/src/Number/formatNumber.ts#L20)

The formatting style
