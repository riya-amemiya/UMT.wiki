[umt](../wiki/globals) / drop

# Function: drop()

> **drop**\<`T`\>(`array`, `n?`, `direction?`): `T`[]

Defined in: [Array/drop.ts:13](https://github.com/riya-amemiya/UMT/blob/e7a85fdc1edefe8dcaa7933c2bdbfa078a783bd1/package/main/src/Array/drop.ts#L13)

Returns a new array with n elements removed from the specified direction

## Type Parameters

### T

`T`

## Parameters

### array

`T`[]

The target array

### n?

`number` = `1`

The number of elements to remove, none if negative

### direction?

`"left"` \| `"right"` \| `"between"`

The direction to remove elements from (default: "left")

## Returns

`T`[]

A new array with n elements removed

## Examples

```ts
drop([1, 2, 3, 4, 5], 2); // [3, 4, 5]
```

```ts
drop([1, 2, 3, 4, 5], 2, "left"); // [3, 4, 5]
```

```ts
drop([1, 2, 3, 4, 5], 2, "right"); // [1, 2, 3]
```

```ts
drop([1, 2, 3, 4, 5], 1, "between"); // [1, 2, 4, 5]
```
