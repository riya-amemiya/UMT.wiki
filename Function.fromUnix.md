[umt](../wiki/globals) / fromUnix

# Function: fromUnix()

> **fromUnix**(`value`, `unit?`): `Date`

Defined in: [Date/fromUnix.ts:14](https://github.com/riya-amemiya/UMT/blob/3ef32d37219802816ac5ead8f282445f3169337c/package/main/src/Date/fromUnix.ts#L14)

Creates a Date from a Unix timestamp.
Default unit is seconds.

## Parameters

### value

`number`

Timestamp value

### unit?

[`UnixTimeUnit`](../wiki/TypeAlias.UnixTimeUnit) = `"s"`

Seconds or milliseconds

## Returns

`Date`

Date for the given epoch offset

## Example

```ts
fromUnix(0).getTime(); // 0
fromUnix(1_700_000_000_123, "ms").getTime(); // 1700000000123
```
