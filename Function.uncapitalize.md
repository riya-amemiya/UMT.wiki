[umt](../wiki/globals) / uncapitalize

# Function: uncapitalize()

> **uncapitalize**(`string_`): `string`

Defined in: [String/uncapitalize.ts:10](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/String/uncapitalize.ts#L10)

Lowercases the first grapheme of a string. Surrogate-pair safe.

## Parameters

### string\_

`string`

Input string

## Returns

`string`

String with the first grapheme lowercased

## Example

```ts
uncapitalize("Hello"); // "hello"
uncapitalize("ÉCLAIR"); // "éCLAIR"
```
