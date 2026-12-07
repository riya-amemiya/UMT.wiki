[umt](../wiki/globals) / hslaToRgba

# Function: hslaToRgba()

> **hslaToRgba**(`h`, `s`, `l`, `a?`): `object`

Defined in: [Color/hslaToRgba.ts:17](https://github.com/riya-amemiya/UMT/blob/0eac3d1b40a96b7894a5cf294645cfc734c8a2e8/package/main/src/Color/hslaToRgba.ts#L17)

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
hslaToRgba(120, 50, 50, 1) // { r: 64, g: 191, b: 64, a: 1 }
```
