[umt](../wiki/globals) / fromUnix

# Function: fromUnix()

> **fromUnix**(`value`, `unit?`): `Date`

Defined in: [Date/fromUnix.ts:16](https://github.com/riya-amemiya/UMT/blob/4ee74acd002409b7eafddddd8bbd0a4a6b772434/package/main/src/Date/fromUnix.ts#L16)

Creates a Date from a Unix timestamp.
Default unit is seconds. A timestamp between two milliseconds is rounded to the
nearest one.

## Parameters

### value

`number`

Timestamp value

### unit?

[`UnixTimeUnit`](../wiki/TypeAlias.UnixTimeUnit)

Seconds or milliseconds

## Returns

`Date`

Date for the given epoch offset

## Example

```ts
fromUnix(0).getTime(); // 0
fromUnix(1.001).getTime(); // 1001
fromUnix(1_700_000_000_123, "ms").getTime(); // 1700000000123
```
