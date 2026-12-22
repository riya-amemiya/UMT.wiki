[umt](../wiki/globals) / division

# Function: division()

> **division**\<`T`\>(`x`, `y`, `isFloor?`): `T` *extends* `true` ? `number` : `number`[]

Defined in: [Math/division.ts:23](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Math/division.ts#L23)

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
