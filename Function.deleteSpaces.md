[umt](../wiki/globals) / deleteSpaces

# Function: deleteSpaces()

> **deleteSpaces**(`string_`): `string`

Defined in: [String/deleteSpaces.ts:11](https://github.com/riya-amemiya/UMT/blob/bd76b643d2ba83e23b351aaffc553880cf1ac464/package/main/src/String/deleteSpaces.ts#L11)

Removes all whitespace characters from a string

## Parameters

### string\_

`string`

Input string

## Returns

`string`

String with all whitespace characters removed

## Example

```typescript
deleteSpaces("Hello World");  // Returns: "HelloWorld"
deleteSpaces("  tab\t space ");  // Returns: "tabspace"
```
