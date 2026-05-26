[umt](../wiki/globals) / isNotNullish

# Function: isNotNullish()

> **isNotNullish**\<`T`\>(`value`): value is Exclude\<T, null \| undefined\>

Defined in: [Predicate/isNotNullish.ts:11](https://github.com/riya-amemiya/UMT/blob/98c94577ded278a7d31379e1d80499b366b4a8e4/package/main/src/Predicate/isNotNullish.ts#L11)

Checks whether a value is null or undefined

## Type Parameters

### T

`T`

## Parameters

### value

`T`

The value to check

## Returns

value is Exclude\<T, null \| undefined\>

True if the value is null or undefined

## Example

```ts
isNotNullish(null); // false
isNotNullish(undefined); // false
isNotNullish(0); // true
isNotNullish(""); // true
```
