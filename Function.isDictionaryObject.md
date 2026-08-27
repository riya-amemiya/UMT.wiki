[umt](../wiki/globals) / isDictionaryObject

# Function: isDictionaryObject()

> **isDictionaryObject**\<`T`\>(`object`): `object is T`

Defined in: [Validate/isDictionaryObject.ts:8](https://github.com/riya-amemiya/UMT/blob/c361bda42fc03cdff1e804ad7855acbdf2f12989/package/main/src/Validate/isDictionaryObject.ts#L8)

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
