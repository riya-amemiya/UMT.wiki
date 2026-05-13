[umt](../wiki/globals) / templateLiteral

# Function: templateLiteral()

> **templateLiteral**\<`Parts`\>(`parts`, `message?`): (`value`) => [`TemplateLiteralReturnType`](../wiki/Interface.TemplateLiteralReturnType)\<[`BuildTemplateLiteral`](../wiki/TypeAlias.BuildTemplateLiteral)\<`Parts`\>\>

Defined in: [Validate/templateLiteral/core.ts:103](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/templateLiteral/core.ts#L103)

Creates a validator that checks whether a value matches a template literal
pattern. Each part is either a string literal that must appear verbatim or
a primitive validator (string / number / boolean / bigint) that contributes
a regex fragment.

## Type Parameters

### Parts

`Parts` *extends* readonly [`TemplateLiteralPart`](../wiki/TypeAlias.TemplateLiteralPart)[]

Tuple describing the template parts

## Parameters

### parts

`Parts`

Tuple of literal strings and primitive validators

### message?

`string`

Custom error message for validation failure

## Returns

- Validator function for template literal strings

(`value`) => [`TemplateLiteralReturnType`](../wiki/Interface.TemplateLiteralReturnType)\<[`BuildTemplateLiteral`](../wiki/TypeAlias.BuildTemplateLiteral)\<`Parts`\>\>
