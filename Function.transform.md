[umt](../wiki/globals) / transform

# Function: transform()

> **transform**\<`T`, `U`\>(`function_`): (`input`) => `T` *extends* readonly `unknown`[] ? `U`[] : `U`

Defined in: [Pipe/transform.ts:10](https://github.com/riya-amemiya/UMT/blob/8d7532038f8233f6a8dadfbd6d608404c2d720ee/package/main/src/Pipe/transform.ts#L10)

Creates a pipe operator that applies a function to each element of an array,
or to the value itself when the input is not an array

## Type Parameters

### T

`T`

### U

`U`

## Parameters

### function\_

(`value`) => `U`

The function to apply

## Returns

An operator that transforms each element or the value

(`input`) => `T` *extends* readonly `unknown`[] ? `U`[] : `U`

## Example

```ts
pipe([1, 2, 3], transform((x) => x * 2)); // [2, 4, 6]
pipe(2, transform((x) => x * 2)); // 4
```
