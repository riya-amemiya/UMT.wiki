[umt](../wiki/globals) / buildUrl

# Function: buildUrl()

> **buildUrl**(`base`, `parameters?`): `string`

Defined in: [URL/buildUrl.ts:27](https://github.com/riya-amemiya/UMT/blob/bc2847a5aad08ba9722941817a02c5ade6f4ca9a/package/main/src/URL/buildUrl.ts#L27)

Builds a URL with query parameters appended.

## Parameters

### base

`string`

The base URL string

### parameters?

`Record`\<`string`, `string`\> = `{}`

## Returns

`string`

The complete URL string with query parameters

## Remarks

**Prototype pollution warning:** This function does not filter out
prototype-polluting keys (`__proto__`, `constructor`, `prototype`).
If processing user-controlled input, sanitize with the appropriate
`removePrototype*` helper before calling this function:
- `removePrototype` — shallow sanitization of a single object
- `removePrototypeDeep` — recursive sanitization of a single object (for deeply nested data)
- `removePrototypeMap` — shallow sanitization of an array of objects
- `removePrototypeMapDeep` — recursive sanitization of an array of objects (for deeply nested data)

## Example

```typescript
buildUrl("https://example.com", { page: "1", q: "search" });
// "https://example.com/?page=1&q=search"

buildUrl("https://example.com/path", { foo: "bar" });
// "https://example.com/path?foo=bar"
```
