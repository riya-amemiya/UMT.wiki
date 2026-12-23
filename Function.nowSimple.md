[umt](../wiki/globals) / nowSimple

# Function: nowSimple()

> **nowSimple**(`timeDifference?`): `Date`

Defined in: [Simple/Date/nowSimple.ts:12](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/Simple/Date/nowSimple.ts#L12)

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
