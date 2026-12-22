[umt](../wiki/globals) / WithoutUndefinedReturn

# Type Alias: WithoutUndefinedReturn\<R\>

> **WithoutUndefinedReturn**\<`R`\> = \[`Exclude`\<`R`, [`UndefinedReturn`](../wiki/Interface.UndefinedReturn)\>\] *extends* \[`never`\] ? `R` : `Exclude`\<`R`, [`UndefinedReturn`](../wiki/Interface.UndefinedReturn)\>

Defined in: [Validate/object/required.ts:23](https://github.com/riya-amemiya/UMT/blob/e7a85fdc1edefe8dcaa7933c2bdbfa078a783bd1/package/main/src/Validate/object/required.ts#L23)

Return type of a wrapped validator without the result that `optional()` adds.
A return type that would vanish altogether, such as one whose tag is `any`,
is kept.

## Type Parameters

### R

`R`
