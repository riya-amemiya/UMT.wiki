[umt](../wiki/globals) / rgbaToHsla

# Function: rgbaToHsla()

> **rgbaToHsla**(`rgba`): `object`

Defined in: [Color/rgbaToHsla.ts:13](https://github.com/riya-amemiya/UMT/blob/ea0876a68c4117e777efcd16c7c979a34b2a8e30/package/main/src/Color/rgbaToHsla.ts#L13)

Convert RGBA color values to HSLA color space

## Parameters

### rgba

Object containing r, g, b values (0-255) and optional a (0-1)

#### a?

`number` = `1`

#### b

`number`

#### g

`number`

#### r

`number`

## Returns

`object`

HSLA values (h as 0-360, s and l as 0-100, a as 0-1)

### a

> **a**: `number`

### h

> **h**: `number`

### l

> **l**: `number`

### s

> **s**: `number`

## Example

```ts
rgbaToHsla({ r: 100, g: 100, b: 100, a: 1 }); // { h: 0, s: 0, l: 39.22, a: 1 }
```
