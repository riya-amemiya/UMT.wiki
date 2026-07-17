[umt](../wiki/globals) / isDictionaryObject

# Function: isDictionaryObject()

> **isDictionaryObject**\<`T`\>(`object`): `object is T`

Defined in: [Validate/isDictionaryObject.ts:8](https://github.com/riya-amemiya/UMT/blob/6b99ed7e299cd3137663834b90ace9cff0fa7b81/package/main/src/Validate/isDictionaryObject.ts#L8)

Determines if the value is a dictionary-type object

## Type Parameters

### T

`T` *extends* `object`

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
