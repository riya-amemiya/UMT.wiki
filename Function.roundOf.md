[umt](../wiki/globals) / roundOf

# Function: roundOf()

> **roundOf**(`value`, `precision?`): `number`

Defined in: [Math/roundOf.ts:10](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/Math/roundOf.ts#L10)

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
