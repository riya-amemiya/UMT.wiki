[umt](../wiki/globals) / getLuminance

# Function: getLuminance()

> **getLuminance**(`rgba`): `number`

Defined in: [Color/getLuminance.ts:17](https://github.com/riya-amemiya/UMT/blob/976c1f6ca6c9a290714391d898e5e9de39f2781c/package/main/src/Color/getLuminance.ts#L17)

Calculate the WCAG 2.1 relative luminance of an RGBA color

## Parameters

### rgba

Object containing r, g, b values (0-255) and optional a (0-1); alpha does not affect the result

#### a?

`number`

#### b

`number`

#### g

`number`

#### r

`number`

## Returns

`number`

Relative luminance from 0 (black) to 1 (white)

## Examples

```ts
getLuminance({ r: 255, g: 255, b: 255 }); // 1
```

```ts
getLuminance({ r: 255, g: 0, b: 0, a: 1 }); // 0.2126
```
