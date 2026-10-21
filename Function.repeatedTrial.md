[umt](../wiki/globals) / repeatedTrial

# Function: repeatedTrial()

> **repeatedTrial**(`n`, `r`, `p`): `number`[]

Defined in: [Math/repeatedTrial.ts:11](https://github.com/riya-amemiya/UMT/blob/99787b08684edb56b3cd520b447fe501aef41806/package/main/src/Math/repeatedTrial.ts#L11)

Calculate probability in repeated trials

## Parameters

### n

`number`

Number of trials

### r

`number`

Number of successes

### p

Probability fraction (x/y)

#### x

`number`

#### y

`number`

## Returns

`number`[]

Array containing [numerator, denominator]

## Example

```ts
repeatedTrial(5, 2, {x: 1/3, y: 2/3}); // [10, 27]
```
