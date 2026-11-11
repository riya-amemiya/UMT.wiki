[umt](../wiki/globals) / set

# Function: set()

> **set**\<`T`\>(`object`, `path`, `value`): `T`

Defined in: [Object/set.ts:21](https://github.com/riya-amemiya/UMT/blob/7dd0f27b46e9c5676e531de5087fef6336f78002/package/main/src/Object/set.ts#L21)

Sets a value at a deeply nested path on an object, mutating it.
Creates intermediate objects as needed.

## Type Parameters

### T

`T` *extends* `object`

Type of the source object

## Parameters

### object

`T`

Target object (mutated)

### path

`string` \| `string`[]

Dot-separated string or path segments array

### value

`unknown`

Value to assign at the path

## Returns

`T`

The same object reference, for chaining

## Remarks

**Prototype pollution warning:** This function does not filter out
prototype-polluting keys (`__proto__`, `constructor`, `prototype`).
Sanitize user-controlled paths before calling.

## Example

```ts
set({}, "a.b.c", 1); // { a: { b: { c: 1 } } }
```
