[umt](../wiki/globals) / hexaToRgba

# Function: hexaToRgba()

> **hexaToRgba**(`hex`): `object`

Defined in: [Color/hexaToRgba.ts:10](https://github.com/riya-amemiya/UMT/blob/22a444d3bceb3c17e83c12e1fd45ea63caaedd1e/package/main/src/Color/hexaToRgba.ts#L10)

Convert hexadecimal color code to RGBA color values

## Parameters

### hex

`string`

Hexadecimal color code (3, 6, or 8 digits with #)

## Returns

`object`

RGBA values (r, g, b as 0-255, a as 0-1)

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

## Throws

If the hex code format is invalid
