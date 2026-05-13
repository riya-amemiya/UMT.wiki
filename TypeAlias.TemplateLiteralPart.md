[umt](../wiki/globals) / TemplateLiteralPart

# Type Alias: TemplateLiteralPart

> **TemplateLiteralPart** = `string` \| `AnyValidator`

Defined in: [Validate/templateLiteral/core.ts:20](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/templateLiteral/core.ts#L20)

Allowed parts of a template literal definition. Each element is either a
string literal that must appear verbatim, or a primitive validator whose
accepted shape is converted to a regex fragment at construction time.
