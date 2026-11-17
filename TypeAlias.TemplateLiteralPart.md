[umt](../wiki/globals) / TemplateLiteralPart

# Type Alias: TemplateLiteralPart

> **TemplateLiteralPart** = `string` \| [`TemplateLiteralAnyValidator`](../wiki/TypeAlias.TemplateLiteralAnyValidator)

Defined in: [Validate/templateLiteral/core.ts:24](https://github.com/riya-amemiya/UMT/blob/d3594f4b9ac0ae4412578532c0a7ca60b78184d7/package/main/src/Validate/templateLiteral/core.ts#L24)

Allowed parts of a template literal definition. Each element is either a
string literal that must appear verbatim, or a primitive validator whose
accepted shape is converted to a regex fragment at construction time.
