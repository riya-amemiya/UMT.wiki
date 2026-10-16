[umt](../wiki/globals) / normalizeWhitespace

# Function: normalizeWhitespace()

> **normalizeWhitespace**(`string_`): `string`

Defined in: [String/normalizeWhitespace.ts:10](https://github.com/riya-amemiya/UMT/blob/21e80b3080a2ed4c89a3ee49b78c408644a9f74e/package/main/src/String/normalizeWhitespace.ts#L10)

Collapses consecutive whitespace characters into a single space and trims
the result. Unlike `deleteSpaces`, which removes all whitespace, this keeps
words separated by single spaces.

## Parameters

### string\_

`string`

Input string

## Returns

`string`

String with normalized whitespace

## Example

```ts
normalizeWhitespace("  hello   world \t\n foo "); // "hello world foo"
```
