[umt](../wiki/globals) / calculator

# Function: calculator()

> **calculator**\<`T`\>(`expression`, `exchange?`): `string`

Defined in: [Math/calculator/calculator.ts:15](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Math/calculator/calculator.ts#L15)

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
