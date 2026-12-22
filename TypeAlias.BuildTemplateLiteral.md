[umt](../wiki/globals) / BuildTemplateLiteral

# Type Alias: BuildTemplateLiteral\<Parts\>

> **BuildTemplateLiteral**\<`Parts`\> = `Parts` *extends* readonly \[infer Head, `...(infer Tail extends readonly TemplateLiteralPart[])`\] ? \`$\{Extract\<PartToTemplate\<Head\>, string \| number \| bigint \| boolean\>\}$\{BuildTemplateLiteral\<Tail\>\}\` : `""`

Defined in: [Validate/templateLiteral/core.ts:51](https://github.com/riya-amemiya/UMT/blob/4c10b4bf4c36997963d6579b4408783a9127b5b9/package/main/src/Validate/templateLiteral/core.ts#L51)

Builds the template literal type produced by joining `Parts`. Each part is
mapped to either its literal string value or to the runtime type that the
corresponding validator accepts.

## Type Parameters

### Parts

`Parts` *extends* readonly [`TemplateLiteralPart`](../wiki/TypeAlias.TemplateLiteralPart)[]
