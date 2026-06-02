[umt](../wiki/globals) / escapeRegExp

# Function: escapeRegExp()

> **escapeRegExp**(`string`): `string`

Defined in: [Tool/escapeRegExp.ts:8](https://github.com/riya-amemiya/UMT/blob/ea0876a68c4117e777efcd16c7c979a34b2a8e30/package/main/src/Tool/escapeRegExp.ts#L8)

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
