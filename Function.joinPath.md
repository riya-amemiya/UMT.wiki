[umt](../wiki/globals) / joinPath

# Function: joinPath()

> **joinPath**(...`segments`): `string`

Defined in: [URL/joinPath.ts:24](https://github.com/riya-amemiya/UMT/blob/f37f69c2b5026fb6cc43b1ea1670ddb45cba59b1/package/main/src/URL/joinPath.ts#L24)

Joins multiple path segments into a single path,
normalizing slashes between segments.

Leading slash of the first segment is preserved.
Trailing slash of the last segment is preserved.
All intermediate slashes are normalized to a single slash.

## Parameters

### segments

...`string`[]

The path segments to join

## Returns

`string`

The joined and normalized path

## Example

```typescript
joinPath("https://example.com/", "/api/", "/users");
// "https://example.com/api/users"

joinPath("/a/", "/b/", "/c");
// "/a/b/c"

joinPath("a", "b", "c");
// "a/b/c"
```
