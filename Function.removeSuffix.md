[umt](../wiki/globals) / removeSuffix

# Function: removeSuffix()

> **removeSuffix**(`string_`, `suffix`): `string`

Defined in: [String/removeSuffix.ts:12](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/String/removeSuffix.ts#L12)

Removes the given suffix from the end of a string once, if present.
Unlike `trimEndCharacters`, which removes any of a set of characters
repeatedly, this removes the exact suffix a single time.

## Parameters

### string\_

`string`

Input string

### suffix

`string`

Suffix to remove

## Returns

`string`

String without the trailing suffix

## Example

```ts
removeSuffix("file.txt", ".txt"); // "file"
removeSuffix("file", ".txt"); // "file"
```
