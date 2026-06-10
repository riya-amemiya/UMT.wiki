[umt](../wiki/globals) / isNullish

# Function: isNullish()

> **isNullish**(`value`): value is null \| undefined

Defined in: [Predicate/isNullish.ts:11](https://github.com/riya-amemiya/UMT/blob/f37f69c2b5026fb6cc43b1ea1670ddb45cba59b1/package/main/src/Predicate/isNullish.ts#L11)

Checks whether a value is null or undefined

## Parameters

### value

`unknown`

The value to check

## Returns

value is null \| undefined

True if the value is null or undefined

## Example

```ts
isNullish(null); // true
isNullish(undefined); // true
isNullish(0); // false
isNullish(""); // false
```
