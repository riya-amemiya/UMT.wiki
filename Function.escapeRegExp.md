[umt](../wiki/globals) / escapeRegExp

# Function: escapeRegExp()

> **escapeRegExp**(`string`): `string`

Defined in: [Tool/escapeRegExp.ts:8](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Tool/escapeRegExp.ts#L8)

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
