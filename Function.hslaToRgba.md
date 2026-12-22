[umt](../wiki/globals) / hslaToRgba

# Function: hslaToRgba()

> **hslaToRgba**(`h`, `s`, `l`, `a?`): `object`

Defined in: [Color/hslaToRgba.ts:16](https://github.com/riya-amemiya/UMT/blob/2a916a624edeb38da41102a19d4923a3be67bfad/package/main/src/Color/hslaToRgba.ts#L16)

Convert HSLA color values to RGBA color space

## Parameters

### h

`number`

Hue angle in degrees (0-360)

### s

`number`

Saturation percentage (0-100)

### l

`number`

Lightness percentage (0-100)

### a?

`number` = `1`

Alpha value (0-1)

## Returns

`object`

RGBA values (r, g, b as 0-255 rounded to two decimals, a as 0-1)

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
hslaToRgba(120, 50, 50, 1) // { r: 63.75, g: 191.25, b: 63.75, a: 1 }
```
