[umt](../wiki/globals) / lcm

# Function: lcm()

> **lcm**(`x`, `y`, ...`z`): `number`

Defined in: [Math/lcm.ts:23](https://github.com/riya-amemiya/UMT/blob/5c3c1c72f017b68d1682f61639cafd77d8f75e2e/package/main/src/Math/lcm.ts#L23)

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
