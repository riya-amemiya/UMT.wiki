[umt](../wiki/globals) / ensureSuffix

# Function: ensureSuffix()

> **ensureSuffix**(`string_`, `suffix`): `string`

Defined in: [String/ensureSuffix.ts:11](https://github.com/riya-amemiya/UMT/blob/0eac3d1b40a96b7894a5cf294645cfc734c8a2e8/package/main/src/String/ensureSuffix.ts#L11)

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
