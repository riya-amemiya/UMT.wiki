[umt](../wiki/globals) / deleteSpaces

# Function: deleteSpaces()

> **deleteSpaces**(`string_`): `string`

Defined in: [String/deleteSpaces.ts:11](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/String/deleteSpaces.ts#L11)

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
