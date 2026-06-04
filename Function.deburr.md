[umt](../wiki/globals) / deburr

# Function: deburr()

> **deburr**(`string_`): `string`

Defined in: [String/deburr.ts:10](https://github.com/riya-amemiya/UMT/blob/6e8545507feda6c84bce7e6c04e7d5df8aef3974/package/main/src/String/deburr.ts#L10)

Removes diacritical marks from a string by decomposing characters and
stripping the combining marks (e.g. "é" becomes "e").

## Parameters

### string\_

`string`

Input string

## Returns

`string`

String without diacritical marks

## Example

```ts
deburr("déjà vu"); // "deja vu"
deburr("Crème brûlée"); // "Creme brulee"
```
