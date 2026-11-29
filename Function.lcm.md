[umt](../wiki/globals) / lcm

# Function: lcm()

> **lcm**(`x`, `y`, ...`z`): `number`

Defined in: [Math/lcm.ts:23](https://github.com/riya-amemiya/UMT/blob/4a98ccdef4484c71c0a6b49789e55da42f6146e5/package/main/src/Math/lcm.ts#L23)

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
