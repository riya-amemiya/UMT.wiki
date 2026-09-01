[umt](../wiki/globals) / division

# Function: division()

> **division**\<`T`\>(`x`, `y`, `isFloor?`): `T` *extends* `true` ? `number` : `number`[]

Defined in: [Math/division.ts:12](https://github.com/riya-amemiya/UMT/blob/89fddcef74aebcdf50f78d9f7ae36c114d9c02aa/package/main/src/Math/division.ts#L12)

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
