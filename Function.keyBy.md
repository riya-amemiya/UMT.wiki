[umt](../wiki/globals) / keyBy

# Function: keyBy()

> **keyBy**\<`T`\>(`collection`, `iteratee?`): `Record`\<[`PropertyName`](../wiki/TypeAlias.PropertyName), `T`\>

Defined in: [Object/keyBy.ts:20](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/Object/keyBy.ts#L20)

Creates an object composed of keys generated from the results of running each element of collection through iteratee

## Type Parameters

### T

`T`

## Parameters

### collection

`Record`\<[`PropertyName`](../wiki/TypeAlias.PropertyName), `T`\> \| `T`[]

The collection to iterate over

### iteratee?

[`Iteratee`](../wiki/TypeAlias.Iteratee)\<`T`\>

The iteratee function or property name to generate the key

## Returns

`Record`\<[`PropertyName`](../wiki/TypeAlias.PropertyName), `T`\>

## Remarks

**Prototype pollution warning:** This function does not filter out
prototype-polluting keys (`__proto__`, `constructor`, `prototype`).
If processing user-controlled input, sanitize with the appropriate
`removePrototype*` helper before calling this function:
- `removePrototype` — shallow sanitization of a single object
- `removePrototypeDeep` — recursive sanitization of a single object (for deeply nested data)
- `removePrototypeMap` — shallow sanitization of an array of objects
- `removePrototypeMapDeep` — recursive sanitization of an array of objects (for deeply nested data)
