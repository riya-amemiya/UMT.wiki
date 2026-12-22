[umt](../wiki/globals) / uncapitalize

# Function: uncapitalize()

> **uncapitalize**(`string_`): `string`

Defined in: [String/uncapitalize.ts:10](https://github.com/riya-amemiya/UMT/blob/4c10b4bf4c36997963d6579b4408783a9127b5b9/package/main/src/String/uncapitalize.ts#L10)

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
