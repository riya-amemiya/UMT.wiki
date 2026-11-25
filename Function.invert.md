[umt](../wiki/globals) / invert

# Function: invert()

> **invert**\<`K`, `V`\>(`object`): `Record`\<`V`, `K`\>

Defined in: [Object/invert.ts:12](https://github.com/riya-amemiya/UMT/blob/8a1470d567fdc1ee5defe93cb083b52fdce907df/package/main/src/Object/invert.ts#L12)

Creates a new object with keys and values swapped.
If multiple keys share the same value, later entries overwrite earlier ones.

## Type Parameters

### K

`K` *extends* `PropertyKey`

Key type of the input object (must be a PropertyKey)

### V

`V` *extends* `PropertyKey`

Value type of the input object (must be a PropertyKey)

## Parameters

### object

`Record`\<`K`, `V`\>

Source object

## Returns

`Record`\<`V`, `K`\>

A new object with keys and values swapped

## Example

```ts
invert({ a: 1, b: 2 }); // { 1: "a", 2: "b" }
```
