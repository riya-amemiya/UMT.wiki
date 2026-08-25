[umt](../wiki/globals) / isDeepEqual

# Function: isDeepEqual()

> **isDeepEqual**(`a`, `b`, `options?`): `boolean`

Defined in: [Validate/isDeepEqual.ts:29](https://github.com/riya-amemiya/UMT/blob/67a45ea18622428b9f304a5e4f1ca78d8ab34786/package/main/src/Validate/isDeepEqual.ts#L29)

Performs a deep equality comparison between two values

## Parameters

### a

`unknown`

First value to compare

### b

`unknown`

Second value to compare

### options?

[`IsDeepEqualOptions`](../wiki/Interface.IsDeepEqualOptions) = `{}`

Comparison options

## Returns

`boolean`

true if values are deeply equal, false otherwise

## Example

```typescript
isDeepEqual({ a: 1, b: [2, 3] }, { b: [2, 3], a: 1 }); // true
isDeepEqual([1, 2, 3], [3, 2, 1]); // false
isDeepEqual([1, 2, 3], [3, 2, 1], { strictOrder: false }); // true
isDeepEqual(new Set([1, 2]), new Set([2, 1])); // true
isDeepEqual(new Map([['a', 1]]), new Map([['a', 1]])); // true
```
