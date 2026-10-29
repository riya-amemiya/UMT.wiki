[umt](../wiki/globals) / calculator

# Function: calculator()

> **calculator**\<`T`\>(`expression`, `exchange?`): `string`

Defined in: [Math/calculator/calculator.ts:15](https://github.com/riya-amemiya/UMT/blob/cb8f66cd65eec3e907d2e1df26a79a76ed9c5e5b/package/main/src/Math/calculator/calculator.ts#L15)

Calculator function that handles mathematical expressions and simple equations
Supports parentheses, signs, and currency conversion
Handles simple equations with single-character variables

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `string` \| `number`\>

## Parameters

### expression

`string`

Mathematical expression or equation

### exchange?

`T`

Exchange rates for currency conversion

## Returns

`string`

Calculation result

## Examples

```ts
calculator("1+2"); // "3"
```

```ts
calculator("(2+3)*4"); // "20"
```

```ts
calculator("x=5"); // "x=5"
```
