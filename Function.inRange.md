[umt](../wiki/globals) / inRange

# Function: inRange()

> **inRange**(`value`, `start`, `end?`): `boolean`

Defined in: [Math/inRange.ts:19](https://github.com/riya-amemiya/UMT/blob/4c10b4bf4c36997963d6579b4408783a9127b5b9/package/main/src/Math/inRange.ts#L19)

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

`number` = `0`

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
