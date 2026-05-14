[umt](../wiki/globals) / formatRelative

# Function: formatRelative()

> **formatRelative**(`date`, `baseDate?`, `locale?`): `string`

Defined in: [Date/formatRelative.ts:33](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Date/formatRelative.ts#L33)

Formats a date relative to a base date using Intl.RelativeTimeFormat.
Picks the largest unit that fits the absolute delta.

## Parameters

### date

`Date`

The target date

### baseDate?

`Date` = `...`

Reference date (defaults to now)

### locale?

`string`

BCP 47 locale tag; uses system locale if omitted

## Returns

`string`

Localized relative-time string

## Example

```ts
formatRelative(new Date(Date.now() - 3600_000), new Date(), "en"); // "1 hour ago"
formatRelative(new Date(Date.now() + 86_400_000), new Date(), "ja"); // "1 日後"
```
