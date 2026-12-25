[umt](../wiki/globals) / templateLiteral

# Function: templateLiteral()

> **templateLiteral**\<`Parts`\>(`parts`, `message?`): ((`value`) => [`TemplateLiteralReturnType`](../wiki/Interface.TemplateLiteralReturnType)\<[`BuildTemplateLiteral`](../wiki/TypeAlias.BuildTemplateLiteral)\<`Parts`\>\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`BuildTemplateLiteral`](../wiki/TypeAlias.BuildTemplateLiteral)\<`Parts`\>, [`BuildTemplateLiteral`](../wiki/TypeAlias.BuildTemplateLiteral)\<`Parts`\>\>

Defined in: [Validate/templateLiteral/core.ts:111](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Validate/templateLiteral/core.ts#L111)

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

`string` = `""`

Custom error message for validation failure

## Returns

((`value`) => [`TemplateLiteralReturnType`](../wiki/Interface.TemplateLiteralReturnType)\<[`BuildTemplateLiteral`](../wiki/TypeAlias.BuildTemplateLiteral)\<`Parts`\>\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`BuildTemplateLiteral`](../wiki/TypeAlias.BuildTemplateLiteral)\<`Parts`\>, [`BuildTemplateLiteral`](../wiki/TypeAlias.BuildTemplateLiteral)\<`Parts`\>\>

- Validator function for template literal strings
