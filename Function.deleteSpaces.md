[umt](../wiki/globals) / deleteSpaces

# Function: deleteSpaces()

> **deleteSpaces**(`string_`): `string`

Defined in: [String/deleteSpaces.ts:11](https://github.com/riya-amemiya/UMT/blob/cb8f66cd65eec3e907d2e1df26a79a76ed9c5e5b/package/main/src/String/deleteSpaces.ts#L11)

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
