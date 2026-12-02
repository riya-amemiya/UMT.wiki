[umt](../wiki/globals) / rgbaToCmyk

# Function: rgbaToCmyk()

> **rgbaToCmyk**(`rgba`): `object`

Defined in: [Color/rgbaToCmyk.ts:11](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Color/rgbaToCmyk.ts#L11)

Convert RGBA color to CMYK color model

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

CMYK values (c, m, y, k as percentages 0-100) and alpha channel

### a

> **a**: `number`

### c

> **c**: `number`

### k

> **k**: `number`

### m

> **m**: `number`

### y

> **y**: `number`

## Example

```ts
rgbaToCmyk({ r: 0, g: 0, b: 0, a: 1 }); // { c: 0, m: 0, y: 0, k: 100, a: 1 }
```
