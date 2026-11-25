[umt](../wiki/globals) / lcm

# Function: lcm()

> **lcm**(`x`, `y`, ...`z`): `number`

Defined in: [Math/lcm.ts:23](https://github.com/riya-amemiya/UMT/blob/8a1470d567fdc1ee5defe93cb083b52fdce907df/package/main/src/Math/lcm.ts#L23)

Least Common Multiple (LCM)

## Parameters

### x

`number`

First number

### y

`number`

Second number

### z

...`number`[]

Additional numbers (optional)

## Returns

`number`

number The LCM of all input numbers, or 0 if any of them is 0

## Examples

```ts
lcm(2, 3); // 6
```

```ts
lcm(2, 3, 4); // 12
```
