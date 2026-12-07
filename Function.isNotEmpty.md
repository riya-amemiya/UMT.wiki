[umt](../wiki/globals) / isNotEmpty

# Function: isNotEmpty()

> **isNotEmpty**(`object`): `boolean`

Defined in: [Validate/isNotEmpty.ts:8](https://github.com/riya-amemiya/UMT/blob/0eac3d1b40a96b7894a5cf294645cfc734c8a2e8/package/main/src/Validate/isNotEmpty.ts#L8)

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
