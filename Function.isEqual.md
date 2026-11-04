[umt](../wiki/globals) / isEqual

# Function: isEqual()

> **isEqual**(`a`, `b`): `boolean`

Defined in: [Validate/isEqual.ts:23](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/Validate/isEqual.ts#L23)

Evaluates true strict equality

## Parameters

### a

`unknown`

### b

`unknown`

## Returns

`boolean`

boolean

## Examples

```ts
isEqual(1, 1); // true
isEqual("test", "test"); // true
isEqual(Number.NaN, Number.NaN); // true
isEqual(-0, +0); // false
```

```ts
const obj = { a: 1 };
isEqual(obj, obj); // true
isEqual(obj, { a: 1 }); // false
```

```ts
const arr = [1, 2, 3];
isEqual(arr, arr); // true
isEqual(arr, [1, 2, 3]); // false
```
