[umt](../wiki/globals) / isNullish

# Function: isNullish()

> **isNullish**(`value`): value is null \| undefined

Defined in: [Predicate/isNullish.ts:11](https://github.com/riya-amemiya/UMT/blob/22c2422bf00923101b15ee2961d2ddbe6112cd7c/package/main/src/Predicate/isNullish.ts#L11)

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
