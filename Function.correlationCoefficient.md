[umt](../wiki/globals) / correlationCoefficient

# Function: correlationCoefficient()

> **correlationCoefficient**(`x`, `y`): `number`

Defined in: [Math/correlationCoefficient.ts:13](https://github.com/riya-amemiya/UMT/blob/67a45ea18622428b9f304a5e4f1ca78d8ab34786/package/main/src/Math/correlationCoefficient.ts#L13)

Calculate the Pearson correlation coefficient between two arrays

## Parameters

### x

`number`[]

First array of numbers

### y

`number`[]

Second array of numbers

## Returns

`number`

Correlation coefficient (-1 to 1)

## Example

```ts
correlationCoefficient([1, 2, 3, 4, 5], [2, 4, 6, 8, 10]); // 1 (perfect positive correlation)
correlationCoefficient([1, 2, 3, 4, 5], [5, 4, 3, 2, 1]); // -1 (perfect negative correlation)
correlationCoefficient([1, 2, 3, 4, 5], [1, 1, 1, 1, 1]); // 0 (no correlation)
```
