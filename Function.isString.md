[umt](../wiki/globals) / isString

# Function: isString()

> **isString**(`value`): `value is string`

Defined in: [Validate/isString.ts:8](https://github.com/riya-amemiya/UMT/blob/d3594f4b9ac0ae4412578532c0a7ca60b78184d7/package/main/src/Validate/isString.ts#L8)

Determines if the value is a string

## Parameters

### value

`unknown`

Value to check

## Returns

`value is string`

boolean - True if the value is a string, false otherwise

## Example

```ts
isString("test"); // true
isString(123); // false
```
