[umt](../wiki/globals) / ultraNumberSort

# Function: ultraNumberSort()

> **ultraNumberSort**(`array`, `ascending?`): `number`[]

Defined in: [Array/ultraNumberSort.ts:9](https://github.com/riya-amemiya/UMT/blob/5c3c1c72f017b68d1682f61639cafd77d8f75e2e/package/main/src/Array/ultraNumberSort.ts#L9)

Ultra-fast sorting specifically optimized for number arrays.
NaN values are placed last in either direction. -0 counts as less than 0, as
in the sort method of typed arrays.

## Parameters

### array

`number`[]

Array of numbers to sort

### ascending?

`boolean` = `true`

Sort in ascending order if true, descending if false

## Returns

`number`[]

Sorted array
