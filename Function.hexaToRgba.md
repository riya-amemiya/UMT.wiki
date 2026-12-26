[umt](../wiki/globals) / hexaToRgba

# Function: hexaToRgba()

> **hexaToRgba**(`hex`): `object`

Defined in: [Color/hexaToRgba.ts:7](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/Color/hexaToRgba.ts#L7)

Convert hexadecimal color code to RGBA color values

## Parameters

### hex

`string`

Hexadecimal color code (3, 6, or 8 digits with #), not validated

## Returns

`object`

RGBA values (r, g, b as 0-255, a as 0-1), NaN for malformed digits

### a

> **a**: `number`

### b

> **b**: `number`

### g

> **g**: `number`

### r

> **r**: `number`

## Example

```ts
hexaToRgba("#00000000") // { r: 0, g: 0, b: 0, a: 0 }
```
