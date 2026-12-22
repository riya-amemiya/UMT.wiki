[umt](../wiki/globals) / joinPath

# Function: joinPath()

> **joinPath**(...`segments`): `string`

Defined in: [URL/joinPath.ts:26](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/URL/joinPath.ts#L26)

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
