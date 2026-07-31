[umt](../wiki/globals) / literalExpression

# Function: literalExpression()

> **literalExpression**(`x`): `string`

Defined in: [Math/calculator/literalExpression.ts:13](https://github.com/riya-amemiya/UMT/blob/3b68dd2ee3745129bd14587d271a76fbeeade9e6/package/main/src/Math/calculator/literalExpression.ts#L13)

Solves literal equations with variables

## Parameters

### x

`string`

Equation string

## Returns

`string`

Solution result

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
