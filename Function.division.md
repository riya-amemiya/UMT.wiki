[umt](../wiki/globals) / division

# Function: division()

> **division**\<`T`\>(`x`, `y`, `isFloor?`): `T` *extends* `true` ? `number` : `number`[]

Defined in: [Math/division.ts:31](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/Math/division.ts#L31)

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
