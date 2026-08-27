[umt](../wiki/globals) / isNotNullish

# Function: isNotNullish()

> **isNotNullish**\<`T`\>(`value`): value is Exclude\<T, null \| undefined\>

Defined in: [Predicate/isNotNullish.ts:11](https://github.com/riya-amemiya/UMT/blob/49fa9dfa0388e069e314ec8f1cdaa023ef94cc3d/package/main/src/Predicate/isNotNullish.ts#L11)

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
