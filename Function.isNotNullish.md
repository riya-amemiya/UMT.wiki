[umt](../wiki/globals) / isNotNullish

# Function: isNotNullish()

> **isNotNullish**\<`T`\>(`value`): value is Exclude\<T, null \| undefined\>

Defined in: [Predicate/isNotNullish.ts:11](https://github.com/riya-amemiya/UMT/blob/7bdb24984498750dbf71ae5d5b8be21cd4bd9035/package/main/src/Predicate/isNotNullish.ts#L11)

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
