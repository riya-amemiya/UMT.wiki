[umt](../wiki/globals) / isDictionaryObject

# Function: isDictionaryObject()

> **isDictionaryObject**\<`T`\>(`object`): `object is T`

Defined in: [Validate/isDictionaryObject.ts:8](https://github.com/riya-amemiya/UMT/blob/25d9329dd97e2cedd62215cddeb98f25806c1313/package/main/src/Validate/isDictionaryObject.ts#L8)

Determines if the value is a dictionary-type object

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `unknown`\>

## Parameters

### object

`unknown`

Value to check

## Returns

`object is T`

true if the value is a dictionary object, false otherwise

## Example

```ts
isDictionaryObject({}); // true
isDictionaryObject([]); // false
```
