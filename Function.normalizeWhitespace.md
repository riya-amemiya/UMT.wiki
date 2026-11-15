[umt](../wiki/globals) / normalizeWhitespace

# Function: normalizeWhitespace()

> **normalizeWhitespace**(`string_`): `string`

Defined in: [String/normalizeWhitespace.ts:10](https://github.com/riya-amemiya/UMT/blob/7416cbd9a934ce99137c1bb5ad3bba71377e15d2/package/main/src/String/normalizeWhitespace.ts#L10)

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
