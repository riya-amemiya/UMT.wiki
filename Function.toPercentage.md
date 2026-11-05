[umt](../wiki/globals) / toPercentage

# Function: toPercentage()

> **toPercentage**(`value`, `total`, `decimals?`): `number`

Defined in: [Number/toPercentage.ts:20](https://github.com/riya-amemiya/UMT/blob/765f4bd7831470d816c3988a7d8c267ad1c3fde6/package/main/src/Number/toPercentage.ts#L20)

Calculates the percentage of a value relative to a total.

Returns 0 when the total is 0 to avoid division by zero.

## Parameters

### value

`number`

The partial value

### total

`number`

The total value

### decimals?

`number` = `2`

The number of decimal places (default 2)

## Returns

`number`

The percentage value

## Example

```typescript
toPercentage(25, 100);      // 25
toPercentage(1, 3);         // 33.33
toPercentage(1, 3, 0);      // 33
toPercentage(0, 0);         // 0
toPercentage(50, 200, 1);   // 25.0 -> 25
```
