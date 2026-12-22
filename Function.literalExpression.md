[umt](../wiki/globals) / literalExpression

# Function: literalExpression()

> **literalExpression**(`x`): `string`

Defined in: [Math/calculator/literalExpression.ts:90](https://github.com/riya-amemiya/UMT/blob/4ee74acd002409b7eafddddd8bbd0a4a6b772434/package/main/src/Math/calculator/literalExpression.ts#L90)

Solves literal equations with variables

## Parameters

### x

`string`

Equation string

## Returns

`string`

Solution result, an empty string if there is no unique
solution, or the equation unchanged if a side is empty or if it is not linear
in one variable

## Examples

```ts
literalExpression("x+1=2"); // "1"
```

```ts
literalExpression("2x=6"); // "3"
```

```ts
literalExpression("3x+2=8"); // "2"
```

```ts
literalExpression("x="); // "x="
```
