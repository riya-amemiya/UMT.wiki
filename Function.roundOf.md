[umt](../wiki/globals) / roundOf

# Function: roundOf()

> **roundOf**(`value`, `precision?`): `number`

Defined in: [Math/roundOf.ts:10](https://github.com/riya-amemiya/UMT/blob/30eba28d0a52ad9af9796b274fa4223fbfcc94c0/package/main/src/Math/roundOf.ts#L10)

Rounds a number to specified decimal places

## Parameters

### value

`number`

Number to round

### precision?

`number` = `0`

Number of decimal places (default: 0)

## Returns

`number`

Rounded number

## Examples

```ts
roundOf(1.234, 2); // 1.23
```

```ts
roundOf(1.235, 2); // 1.24
```

```ts
roundOf(-1.234, 2); // -1.23
```
