[umt](../wiki/globals) / unzip

# Function: unzip()

> **unzip**\<`T`\>(`array`): \{ \[K in string \| number \| symbol\]: T\[K\]\[\] \}

Defined in: [Array/unzip.ts:10](https://github.com/riya-amemiya/UMT/blob/25d9329dd97e2cedd62215cddeb98f25806c1313/package/main/src/Array/unzip.ts#L10)

Splits an array of tuples into one array per tuple position (the inverse of zip)
The number of result arrays is the shortest tuple length, matching zip's truncation.

## Type Parameters

### T

`T` *extends* `unknown`[]

## Parameters

### array

`T`[]

Array of tuples to split

## Returns

\{ \[K in string \| number \| symbol\]: T\[K\]\[\] \}

One array per tuple position

## Example

```ts
unzip([[1, "a"], [2, "b"]]); // [[1, 2], ["a", "b"]]
unzip([[1, "a", true], [2, "b"]]); // [[1, 2], ["a", "b"]]
```
