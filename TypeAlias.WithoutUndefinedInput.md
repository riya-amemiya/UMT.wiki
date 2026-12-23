[umt](../wiki/globals) / WithoutUndefinedInput

# Type Alias: WithoutUndefinedInput\<T, R\>

> **WithoutUndefinedInput**\<`T`, `R`\> = [`UndefinedReturn`](../wiki/Interface.UndefinedReturn) *extends* `R` ? `Exclude`\<`T`, `undefined`\> : `T`

Defined in: [Validate/object/required.ts:32](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/Validate/object/required.ts#L32)

Input of a wrapped validator without the `undefined` that `optional()` adds

## Type Parameters

### T

`T`

### R

`R`
