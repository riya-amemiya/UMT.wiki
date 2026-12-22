[umt](../wiki/globals) / BuildTemplateLiteral

# Type Alias: BuildTemplateLiteral\<Parts\>

> **BuildTemplateLiteral**\<`Parts`\> = `Parts` *extends* readonly \[infer Head, `...(infer Tail extends readonly TemplateLiteralPart[])`\] ? \`$\{Extract\<PartToTemplate\<Head\>, string \| number \| bigint \| boolean\>\}$\{BuildTemplateLiteral\<Tail\>\}\` : `""`

Defined in: [Validate/templateLiteral/core.ts:51](https://github.com/riya-amemiya/UMT/blob/6abc50d401e3b6f84e27364948b7e85491aee020/package/main/src/Validate/templateLiteral/core.ts#L51)

Builds the template literal type produced by joining `Parts`. Each part is
mapped to either its literal string value or to the runtime type that the
corresponding validator accepts.

## Type Parameters

### Parts

`Parts` *extends* readonly [`TemplateLiteralPart`](../wiki/TypeAlias.TemplateLiteralPart)[]
