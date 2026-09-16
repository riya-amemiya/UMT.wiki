[umt](../wiki/globals) / rgbaToHexA

# Function: rgbaToHexA()

> **rgbaToHexA**(`rgba`): `string`

Defined in: [Color/rgbaToHexA.ts:10](https://github.com/riya-amemiya/UMT/blob/d2cf6a6e95e20415361d38524d17f725e5b997ca/package/main/src/Color/rgbaToHexA.ts#L10)

Convert RGBA color to hexadecimal color code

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

`string`

Hexadecimal color code including alpha channel

## Example

```ts
rgbaToHexA({ r: 0, g: 0, b: 0, a: 1 }); // "#000000ff"
```
