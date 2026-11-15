[umt](../wiki/globals) / uncapitalize

# Function: uncapitalize()

> **uncapitalize**(`string_`): `string`

Defined in: [String/uncapitalize.ts:10](https://github.com/riya-amemiya/UMT/blob/976c1f6ca6c9a290714391d898e5e9de39f2781c/package/main/src/String/uncapitalize.ts#L10)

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
