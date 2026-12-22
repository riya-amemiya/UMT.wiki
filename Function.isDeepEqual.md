[umt](../wiki/globals) / isDeepEqual

# Function: isDeepEqual()

> **isDeepEqual**(`a`, `b`, `options?`): `boolean`

Defined in: [Validate/isDeepEqual.ts:34](https://github.com/riya-amemiya/UMT/blob/e7a85fdc1edefe8dcaa7933c2bdbfa078a783bd1/package/main/src/Validate/isDeepEqual.ts#L34)

Performs a deep equality comparison between two values. Objects are compared by
their enumerable own properties, symbol keys included. Errors also need the same
name, message and cause, but not the same stack. Built-ins are compared by the
value they stand for: two invalid dates are equal, and so are two boxed
primitives with the same value.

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
isDeepEqual(new Error("a"), new Error("b")); // false
```
