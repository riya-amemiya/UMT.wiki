[umt](../wiki/globals) / removePrototype

# Function: removePrototype()

> **removePrototype**\<`T`\>(`object`): `Omit`\<`T`, `"__proto__"` \| `"constructor"` \| `"prototype"`\>

Defined in: [Object/removePrototype.ts:15](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/Object/removePrototype.ts#L15)

Creates a new object with the same properties as the given object, but with the prototype polluting properties removed.
("__proto__", "constructor", "prototype" are excluded from the shallow copy)

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `unknown`\>

## Parameters

### object

`T`

The object to remove the prototype polluting properties from.

## Returns

`Omit`\<`T`, `"__proto__"` \| `"constructor"` \| `"prototype"`\>

A new object with the prototype polluting properties removed.

## Example

```typescript
const obj = JSON.parse('{"__proto__":{"polluted":true},"a":1,"b":2}');
const safeObj = removePrototype(obj);
// safeObj is { a: 1, b: 2 } and "__proto__" is removed
```
