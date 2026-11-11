[umt](../wiki/globals) / formatNumber

# Function: formatNumber()

> **formatNumber**(`value`, `options?`): `string`

Defined in: [Number/formatNumber.ts:53](https://github.com/riya-amemiya/UMT/blob/bc2847a5aad08ba9722941817a02c5ade6f4ca9a/package/main/src/Number/formatNumber.ts#L53)

Formats a number using Intl.NumberFormat.

## Parameters

### value

`number`

The number to format

### options?

[`FormatNumberOptions`](../wiki/Interface.FormatNumberOptions) = `{}`

Formatting options

## Returns

`string`

The formatted number string

## Example

```typescript
formatNumber(1234567.89);
// "1,234,567.89" (in en-US locale)

formatNumber(1234567.89, { locale: "de-DE" });
// "1.234.567,89"

formatNumber(0.75, { style: "percent" });
// "75%"

formatNumber(1234.5, {
  style: "currency",
  currency: "USD",
  locale: "en-US",
});
// "$1,234.50"
```
