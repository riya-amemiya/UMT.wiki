[umt](../wiki/globals) / fromUnix

# Function: fromUnix()

> **fromUnix**(`value`, `unit?`): `Date`

Defined in: [Date/fromUnix.ts:14](https://github.com/riya-amemiya/UMT/blob/d3594f4b9ac0ae4412578532c0a7ca60b78184d7/package/main/src/Date/fromUnix.ts#L14)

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
