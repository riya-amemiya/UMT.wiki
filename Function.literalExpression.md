[umt](../wiki/globals) / literalExpression

# Function: literalExpression()

> **literalExpression**(`x`): `string`

Defined in: [Math/calculator/literalExpression.ts:13](https://github.com/riya-amemiya/UMT/blob/d2cf6a6e95e20415361d38524d17f725e5b997ca/package/main/src/Math/calculator/literalExpression.ts#L13)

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
