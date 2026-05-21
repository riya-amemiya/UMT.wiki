[umt](../wiki/globals) / division

# Function: division()

> **division**\<`T`\>(`x`, `y`, `isFloor?`): `T` *extends* `true` ? `number` : `number`[]

Defined in: [Math/division.ts:12](https://github.com/riya-amemiya/UMT/blob/14187c18b1075ef54d569c854a836376d3d07c82/package/main/src/Math/division.ts#L12)

Performs division without floating point errors

## Type Parameters

### T

`T` *extends* `boolean` = `true`

## Parameters

### x

`number`

Dividend

### y

`number`

Divisor

### isFloor?

`T` = `...`

If true, returns quotient; if false, returns [quotient, remainder]

## Returns

`T` *extends* `true` ? `number` : `number`[]

Division result

## Examples

```ts
division(0.1, 0.2); // 0.5
```

```ts
division(10, 3, false); // [3, 1]
```
