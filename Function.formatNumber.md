[umt](../wiki/globals) / formatNumber

# Function: formatNumber()

> **formatNumber**(`value`, `options?`): `string`

Defined in: [Number/formatNumber.ts:53](https://github.com/riya-amemiya/UMT/blob/2cb22a238a6a468880012f92ba124a3f935f36e7/package/main/src/Number/formatNumber.ts#L53)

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
