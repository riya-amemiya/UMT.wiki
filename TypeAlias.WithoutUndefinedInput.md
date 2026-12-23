[umt](../wiki/globals) / WithoutUndefinedInput

# Type Alias: WithoutUndefinedInput\<T, R\>

> **WithoutUndefinedInput**\<`T`, `R`\> = [`UndefinedReturn`](../wiki/Interface.UndefinedReturn) *extends* `R` ? `Exclude`\<`T`, `undefined`\> : `T`

Defined in: [Validate/object/required.ts:32](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/Validate/object/required.ts#L32)

Input of a wrapped validator without the `undefined` that `optional()` adds

## Type Parameters

### T

`T`

### R

`R`
