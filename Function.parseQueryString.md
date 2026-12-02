[umt](../wiki/globals) / parseQueryString

# Function: parseQueryString()

> **parseQueryString**(`query`): `Record`\<`string`, `string`\>

Defined in: [URL/parseQueryString.ts:28](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/URL/parseQueryString.ts#L28)

Parses a query string into a key-value record.

Accepts either a full URL or a raw query string
(with or without leading "?").

## Parameters

### query

`string`

The query string or URL to parse

## Returns

`Record`\<`string`, `string`\>

A record of key-value pairs from the query string

## Remarks

**Prototype pollution warning:** This function does not filter out
prototype-polluting keys (`__proto__`, `constructor`, `prototype`).
If processing user-controlled input, sanitize the result with
`removePrototype` after calling this function.

## Example

```typescript
parseQueryString("?page=1&q=search");
// { page: "1", q: "search" }

parseQueryString("foo=bar&baz=qux");
// { foo: "bar", baz: "qux" }

parseQueryString("https://example.com?a=1&b=2");
// { a: "1", b: "2" }
```
