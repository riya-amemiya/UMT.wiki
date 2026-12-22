[umt](../wiki/globals) / uncapitalize

# Function: uncapitalize()

> **uncapitalize**(`string_`): `string`

Defined in: [String/uncapitalize.ts:10](https://github.com/riya-amemiya/UMT/blob/9373add8dada5d5cfd8ecb7eadc789a24f8a5817/package/main/src/String/uncapitalize.ts#L10)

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
