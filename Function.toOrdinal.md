[umt](../wiki/globals) / toOrdinal

# Function: toOrdinal()

> **toOrdinal**(`value`): `string`

Defined in: [Number/toOrdinal.ts:20](https://github.com/riya-amemiya/UMT/blob/8e2be4c7d047042084cfd2d2032116dc859136e7/package/main/src/Number/toOrdinal.ts#L20)

Converts a number to its English ordinal string representation.

Handles the special cases for 11th, 12th, and 13th
(which end in "th" despite their last digit).

## Parameters

### value

`number`

The number to convert to ordinal form

## Returns

`string`

The ordinal string (e.g., "1st", "2nd", "3rd", "11th")

## Example

```typescript
toOrdinal(1);   // "1st"
toOrdinal(2);   // "2nd"
toOrdinal(3);   // "3rd"
toOrdinal(11);  // "11th"
toOrdinal(21);  // "21st"
toOrdinal(112); // "112th"
```
