[umt](../wiki/globals) / WithoutUndefinedInput

# Type Alias: WithoutUndefinedInput\<T, R\>

> **WithoutUndefinedInput**\<`T`, `R`\> = [`UndefinedReturn`](../wiki/Interface.UndefinedReturn) *extends* `R` ? `Exclude`\<`T`, `undefined`\> : `T`

Defined in: [Validate/object/required.ts:32](https://github.com/riya-amemiya/UMT/blob/4ee74acd002409b7eafddddd8bbd0a4a6b772434/package/main/src/Validate/object/required.ts#L32)

Input of a wrapped validator without the `undefined` that `optional()` adds

## Type Parameters

### T

`T`

### R

`R`
