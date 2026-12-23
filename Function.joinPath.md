[umt](../wiki/globals) / joinPath

# Function: joinPath()

> **joinPath**(...`segments`): `string`

Defined in: [URL/joinPath.ts:28](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/URL/joinPath.ts#L28)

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
