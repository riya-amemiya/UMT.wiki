[umt](../wiki/globals) / cmykToRgba

# Function: cmykToRgba()

> **cmykToRgba**(`c`, `m`, `y`, `k`, `a?`): `object`

Defined in: [Color/cmykToRgba.ts:17](https://github.com/riya-amemiya/UMT/blob/82ddca37cdb414a012c30f28c7b94672a7262ffc/package/main/src/Color/cmykToRgba.ts#L17)

Convert CMYK color values to RGBA color space

## Parameters

### c

`number`

Cyan percentage (0-100)

### m

`number`

Magenta percentage (0-100)

### y

`number`

Yellow percentage (0-100)

### k

`number`

Key/Black percentage (0-100)

### a?

`number` = `1`

Alpha value (0-1)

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
cmykToRgba(100, 100, 0, 60.78) // { r: 0, g: 0, b: 100, a: 1 }
```
