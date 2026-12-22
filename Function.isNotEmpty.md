[umt](../wiki/globals) / isNotEmpty

# Function: isNotEmpty()

> **isNotEmpty**(`object`): `boolean`

Defined in: [Validate/isNotEmpty.ts:8](https://github.com/riya-amemiya/UMT/blob/6abc50d401e3b6f84e27364948b7e85491aee020/package/main/src/Validate/isNotEmpty.ts#L8)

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
