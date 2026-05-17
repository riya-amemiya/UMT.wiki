[umt](../wiki/globals) / inRange

# Function: inRange()

> **inRange**(`value`, `start`, `end?`): `boolean`

Defined in: [Math/inRange.ts:19](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Math/inRange.ts#L19)

Checks if a number is within a given range.
If only two arguments are provided, the range is [0, start).
If three arguments are provided, the range is [min(start, end), max(start, end)).

## Parameters

### value

`number`

The number to check.

### start

`number`

The start of the range, or the end if end is not provided.

### end?

`number`

The end of the range (optional).

## Returns

`boolean`

True if the value is within the range, false otherwise.

## Example

```typescript
inRange(3, 5);      // true  (range: [0, 5))
inRange(5, 5);      // false (range: [0, 5))
inRange(3, 2, 5);   // true  (range: [2, 5))
inRange(3, 5, 2);   // true  (range: [2, 5))
```
