[umt](../wiki/globals) / getDecimalLength

# Function: getDecimalLength()

> **getDecimalLength**(`value`): `number`

Defined in: [Math/getDecimalLength.ts:10](https://github.com/riya-amemiya/UMT/blob/1b431e1b20ae8ed229233aa2d32f7fd5f67413fe/package/main/src/Math/getDecimalLength.ts#L10)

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
