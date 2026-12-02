[umt](../wiki/globals) / mode

# Function: mode()

> **mode**(`array`): `number`[]

Defined in: [Math/mode.ts:12](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Math/mode.ts#L12)

Finds the most frequently occurring value(s) in an array

## Parameters

### array

`number`[]

Array of numbers to find mode for

## Returns

`number`[]

Array of mode values (can be multiple values if there are ties)

## Example

```ts
mode([1, 2, 2, 3, 3, 3]); // [3]
mode([1, 2, 2, 3, 3]); // [2, 3]
mode([1, 2, 3]); // [1, 2, 3]
```
