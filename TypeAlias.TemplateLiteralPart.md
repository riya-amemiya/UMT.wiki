[umt](../wiki/globals) / TemplateLiteralPart

# Type Alias: TemplateLiteralPart

> **TemplateLiteralPart** = `string` \| `AnyValidator`

Defined in: [Validate/templateLiteral/core.ts:20](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/templateLiteral/core.ts#L20)

Allowed parts of a template literal definition. Each element is either a
string literal that must appear verbatim, or a primitive validator whose
accepted shape is converted to a regex fragment at construction time.
