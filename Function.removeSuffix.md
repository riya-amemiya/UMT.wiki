[umt](../wiki/globals) / removeSuffix

# Function: removeSuffix()

> **removeSuffix**(`string_`, `suffix`): `string`

Defined in: [String/removeSuffix.ts:12](https://github.com/riya-amemiya/UMT/blob/eca854b047d913cfaafd57c7bb06892a78e2a8f4/package/main/src/String/removeSuffix.ts#L12)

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
