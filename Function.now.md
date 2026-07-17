[umt](../wiki/globals) / now

# Function: now()

> **now**(`timeDifference?`): `Date`

Defined in: [Date/now.ts:13](https://github.com/riya-amemiya/UMT/blob/6b99ed7e299cd3137663834b90ace9cff0fa7b81/package/main/src/Date/now.ts#L13)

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
