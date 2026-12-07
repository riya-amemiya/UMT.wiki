[umt](../wiki/globals) / mapRange

# Function: mapRange()

> **mapRange**(`value`, `inMin`, `inMax`, `outMin`, `outMax`): `number`

Defined in: [Math/mapRange.ts:16](https://github.com/riya-amemiya/UMT/blob/67f4408b8ee095bb98f79c1c44db73b1c823c196/package/main/src/Math/mapRange.ts#L16)

Maps a value from one range to another without clamping

## Parameters

### value

`number`

Value in the input range

### inMin

`number`

Start of the input range

### inMax

`number`

End of the input range

### outMin

`number`

Start of the output range

### outMax

`number`

End of the output range

## Returns

`number`

The mapped value, or outMin when inMin equals inMax

## Examples

```ts
mapRange(5, 0, 10, 0, 100); // 50
```

```ts
mapRange(0.5, 0, 1, 10, 20); // 15
```

```ts
mapRange(15, 0, 10, 0, 100); // 150
```
