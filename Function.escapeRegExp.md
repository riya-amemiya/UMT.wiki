[umt](../wiki/globals) / escapeRegExp

# Function: escapeRegExp()

> **escapeRegExp**(`string`): `string`

Defined in: [Tool/escapeRegExp.ts:8](https://github.com/riya-amemiya/UMT/blob/257848bed72bfadd5689f16af6d20c7fa3cac148/package/main/src/Tool/escapeRegExp.ts#L8)

Escapes characters in a string for use in a regular expression.

## Parameters

### string

`string`

The string to escape.

## Returns

`string`

The escaped string.

## Example

```ts
escapeRegExp("a.b"); // "a\\.b"
```
