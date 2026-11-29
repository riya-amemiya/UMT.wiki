[umt](../wiki/globals) / now

# Function: now()

> **now**(`timeDifference?`): `Date`

Defined in: [Date/now.ts:13](https://github.com/riya-amemiya/UMT/blob/4a98ccdef4484c71c0a6b49789e55da42f6146e5/package/main/src/Date/now.ts#L13)

Get the current time with a specified UTC offset, regardless of the local timezone

## Parameters

### timeDifference?

[`HoursTypeInt`](../wiki/TypeAlias.HoursTypeInt) = `9`

Hours offset from UTC (default: 9 for Japan Standard Time)

## Returns

`Date`

Current date and time adjusted for the specified UTC offset

## Example

```ts
now(); // Returns current time in JST (UTC+9)
now(0); // Returns current time in UTC
now(1); // Returns current time in UTC+1
```
