[umt](../wiki/globals) / nowSimple

# Function: nowSimple()

> **nowSimple**(`timeDifference?`): `Date`

Defined in: [Simple/Date/nowSimple.ts:12](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/Simple/Date/nowSimple.ts#L12)

Get current date and time

## Parameters

### timeDifference?

[`HoursTypeInt`](../wiki/TypeAlias.HoursTypeInt) \| [`HoursType`](../wiki/TypeAlias.HoursType) = `9`

Time zone difference in hours (default: 9). A value
that is not a finite number counts as 9.

## Returns

`Date`

Current Date object

## Example

```ts
nowSimple(); // 2021-01-01T00:00:00.000Z
```
