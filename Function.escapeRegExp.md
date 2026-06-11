[umt](../wiki/globals) / escapeRegExp

# Function: escapeRegExp()

> **escapeRegExp**(`string`): `string`

Defined in: [Tool/escapeRegExp.ts:8](https://github.com/riya-amemiya/UMT/blob/96b1ea6ed35f4fdd0e954671128bebf09f3db2a4/package/main/src/Tool/escapeRegExp.ts#L8)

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
