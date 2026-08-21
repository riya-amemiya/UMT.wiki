[umt](../wiki/globals) / ensureSuffix

# Function: ensureSuffix()

> **ensureSuffix**(`string_`, `suffix`): `string`

Defined in: [String/ensureSuffix.ts:11](https://github.com/riya-amemiya/UMT/blob/13cdbdab83f35340598f379d18c6293d3bf4b8f0/package/main/src/String/ensureSuffix.ts#L11)

Ensures a string ends with the given suffix, appending it only when it is
not already present.

## Parameters

### string\_

`string`

Input string

### suffix

`string`

Suffix to ensure

## Returns

`string`

String guaranteed to end with the suffix

## Example

```ts
ensureSuffix("file", ".txt"); // "file.txt"
ensureSuffix("file.txt", ".txt"); // "file.txt"
```
