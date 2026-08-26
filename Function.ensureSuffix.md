[umt](../wiki/globals) / ensureSuffix

# Function: ensureSuffix()

> **ensureSuffix**(`string_`, `suffix`): `string`

Defined in: [String/ensureSuffix.ts:11](https://github.com/riya-amemiya/UMT/blob/5c9deca8589e6647c671a60edae3fc65f9604311/package/main/src/String/ensureSuffix.ts#L11)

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
