[umt](../wiki/globals) / isNotEmpty

# Function: isNotEmpty()

> **isNotEmpty**(`object`): `boolean`

Defined in: [Validate/isNotEmpty.ts:8](https://github.com/riya-amemiya/UMT/blob/70f342cef70fbf31888075901a96bc32b0bdfc95/package/main/src/Validate/isNotEmpty.ts#L8)

Checks if an object is not empty

## Parameters

### object

`object`

The object to check

## Returns

`boolean`

true if the object is not empty, false if it is empty

## Example

```ts
isNotEmpty({}); // false
isNotEmpty({ a: 1 }); // true
```
