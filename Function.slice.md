[umt](../wiki/globals) / slice

# Function: slice()

> **slice**(`start?`, `end?`): \<`T`\>(`array`) => `T`[]

Defined in: [Pipe/slice.ts:11](https://github.com/riya-amemiya/UMT/blob/8041f41a19cccb2f138fc5f81a61693b69979181/package/main/src/Pipe/slice.ts#L11)

Creates a pipe operator that returns a section of an array

## Parameters

### start?

`number`

The index to start from, 0 when omitted

### end?

`number`

The index to end before, the array length when omitted

## Returns

An operator that returns the selected elements

\<`T`\>(`array`) => `T`[]

## Example

```ts
pipe([1, 2, 3, 4], slice(1, 3)); // [2, 3]
pipe([1, 2, 3, 4], slice(-2)); // [3, 4]
```
