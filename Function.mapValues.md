[umt](../wiki/globals) / mapValues

# Function: mapValues()

> **mapValues**\<`T`, `R`\>(`object`, `function_`): `Record`\<keyof `T`, `R`\>

Defined in: [Object/mapValues.ts:25](https://github.com/riya-amemiya/UMT/blob/2f7f4c78cdf561c1124df03c1131918afbcc1466/package/main/src/Object/mapValues.ts#L25)

Creates an object with the same keys as the given object, but
with values transformed by the provided function.

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `unknown`\>

### R

`R`

## Parameters

### object

`T`

The source object.

### function\_

(`value`, `key`) => `R`

The function invoked per value. Receives (value, key).

## Returns

`Record`\<keyof `T`, `R`\>

A new object with transformed values.

## Remarks

**Prototype pollution warning:** This function does not filter out
prototype-polluting keys (`__proto__`, `constructor`, `prototype`).
If processing user-controlled input, sanitize with the appropriate
`removePrototype*` helper before calling this function:
- `removePrototype` — shallow sanitization of a single object
- `removePrototypeDeep` — recursive sanitization of a single object (for deeply nested data)
- `removePrototypeMap` — shallow sanitization of an array of objects
- `removePrototypeMapDeep` — recursive sanitization of an array of objects (for deeply nested data)

## Example

```typescript
mapValues({ a: 1, b: 2 }, (value) => value * 2);
// { a: 2, b: 4 }
```
