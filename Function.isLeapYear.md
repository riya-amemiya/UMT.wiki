[umt](../wiki/globals) / isLeapYear

# Function: isLeapYear()

> **isLeapYear**(`year`): `boolean`

Defined in: [Date/isLeapYear.ts:11](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/Date/isLeapYear.ts#L11)

Determine if a given year is a leap year

## Parameters

### year

`number`

The year to check

## Returns

`boolean`

true if the year is a leap year, false otherwise

## Example

```ts
isLeapYear(2000); // Returns true (divisible by 400)
isLeapYear(2020); // Returns true (divisible by 4 but not 100)
isLeapYear(2100); // Returns false (divisible by 100 but not 400)
isLeapYear(2023); // Returns false (not divisible by 4)
```
