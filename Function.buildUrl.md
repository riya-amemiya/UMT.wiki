[umt](../wiki/globals) / buildUrl

# Function: buildUrl()

> **buildUrl**(`base`, `parameters?`): `string`

Defined in: [URL/buildUrl.ts:27](https://github.com/riya-amemiya/UMT/blob/5c9deca8589e6647c671a60edae3fc65f9604311/package/main/src/URL/buildUrl.ts#L27)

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
