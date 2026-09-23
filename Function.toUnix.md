[umt](../wiki/globals) / toUnix

# Function: toUnix()

> **toUnix**(`date`, `unit?`): `number`

Defined in: [Date/toUnix.ts:14](https://github.com/riya-amemiya/UMT/blob/30eba28d0a52ad9af9796b274fa4223fbfcc94c0/package/main/src/Date/toUnix.ts#L14)

Converts a Date to a Unix timestamp.
Default unit is seconds, floored to an integer.

## Parameters

### date

`Date`

Date to convert

### unit?

[`UnixTimeUnit`](../wiki/TypeAlias.UnixTimeUnit) = `"s"`

Seconds or milliseconds

## Returns

`number`

Unix timestamp in the requested unit

## Example

```ts
toUnix(new Date(1_700_000_000_999)); // 1700000000
toUnix(new Date(1_700_000_000_123), "ms"); // 1700000000123
```
