[umt](../wiki/globals) / stringifyQuery

# Function: stringifyQuery()

> **stringifyQuery**(`parameters`): `string`

Defined in: [URL/stringifyQuery.ts:20](https://github.com/riya-amemiya/UMT/blob/1c4ef6bc3b51337cb5e090e135ddbca31e7ce8ee/package/main/src/URL/stringifyQuery.ts#L20)

Serializes a key-value record into a query string.

The inverse of `parseQueryString`. Keys and values are encoded as
`application/x-www-form-urlencoded`, the same way `buildUrl` appends
parameters. The result has no leading "?".

## Parameters

### parameters

`Record`\<`string`, `string`\>

An object of key-value pairs to serialize

## Returns

`string`

The query string, or an empty string for an empty record

## Example

```typescript
stringifyQuery({ page: "1", q: "search" });
// "page=1&q=search"

stringifyQuery({ q: "hello world", tag: "a&b" });
// "q=hello+world&tag=a%26b"
```
