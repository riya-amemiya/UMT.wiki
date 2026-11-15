[umt](../wiki/globals) / correlationCoefficient

# Function: correlationCoefficient()

> **correlationCoefficient**(`x`, `y`): `number`

Defined in: [Math/correlationCoefficient.ts:13](https://github.com/riya-amemiya/UMT/blob/7416cbd9a934ce99137c1bb5ad3bba71377e15d2/package/main/src/Math/correlationCoefficient.ts#L13)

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
