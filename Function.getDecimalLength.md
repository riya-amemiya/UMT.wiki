[umt](../wiki/globals) / getDecimalLength

# Function: getDecimalLength()

> **getDecimalLength**(`value`): `number`

Defined in: [Math/getDecimalLength.ts:10](https://github.com/riya-amemiya/UMT/blob/976c1f6ca6c9a290714391d898e5e9de39f2781c/package/main/src/Math/getDecimalLength.ts#L10)

Gets the number of decimal places in a number

## Parameters

### value

`number`

Number to check

## Returns

`number`

Number of decimal places (0 for integers)

## Example

```ts
getDecimalLength(1.23); // 2
getDecimalLength(100); // 0
getDecimalLength(1.0); // 0
```
