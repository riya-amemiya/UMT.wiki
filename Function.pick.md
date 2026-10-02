[umt](../wiki/globals) / pick

# Function: pick()

> **pick**\<`T`, `K`\>(`object`, ...`keys`): `Pick`\<`T`, `K`\>

Defined in: [Object/pick.ts:26](https://github.com/riya-amemiya/UMT/blob/73d4d578dd105d373c8d81a4f97bad8012cad158/package/main/src/Object/pick.ts#L26)

Creates a new object with only the specified properties from the source object.

## Type Parameters

### T

`T` *extends* `object`

Type of the source object.

### K

`K` *extends* `string` \| `number` \| `symbol`

Type of the keys to extract (subset of T's keys).

## Parameters

### object

`T`

The source object to extract properties from.

### keys

...`K`[]

The property keys to extract.

## Returns

`Pick`\<`T`, `K`\>

A new object containing only the specified properties.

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
const user = { id: 1, name: 'Alice', age: 30 };
const selected = pick(user, 'id', 'name'); // { id: 1, name: 'Alice' }
```
