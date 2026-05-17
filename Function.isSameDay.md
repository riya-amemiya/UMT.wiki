[umt](../wiki/globals) / isSameDay

# Function: isSameDay()

> **isSameDay**(`left`, `right`): `boolean`

Defined in: [Date/isSameDay.ts:10](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Date/isSameDay.ts#L10)

Returns true when two dates represent the same calendar day in local time.

## Parameters

### left

`Date`

First date

### right

`Date`

Second date

## Returns

`boolean`

True if same year/month/day in local time

## Example

```ts
isSameDay(new Date("2025-04-15T01:00"), new Date("2025-04-15T23:00")); // true
isSameDay(new Date("2025-04-15"), new Date("2025-04-16")); // false
```
