[umt](../wiki/globals) / isBusinessDay

# Function: isBusinessDay()

> **isBusinessDay**(`date`, `holidays?`): `boolean`

Defined in: [Date/isBusinessDay.ts:13](https://github.com/riya-amemiya/UMT/blob/22a444d3bceb3c17e83c12e1fd45ea63caaedd1e/package/main/src/Date/isBusinessDay.ts#L13)

Returns true when the given date is a weekday and not in the holidays list.

## Parameters

### date

`Date`

The date to check

### holidays?

`Date`[] = `[]`

Optional list of holiday dates

## Returns

`boolean`

True when weekday and not a listed holiday

## Example

```ts
isBusinessDay(new Date("2025-04-21")); // true (Monday)
isBusinessDay(new Date("2025-04-21"), [new Date("2025-04-21")]); // false
```
