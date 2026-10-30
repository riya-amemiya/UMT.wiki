[umt](../wiki/globals) / removeSuffix

# Function: removeSuffix()

> **removeSuffix**(`string_`, `suffix`): `string`

Defined in: [String/removeSuffix.ts:12](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/String/removeSuffix.ts#L12)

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
