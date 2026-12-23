[umt](../wiki/globals) / unflattenObject

# Function: unflattenObject()

> **unflattenObject**(`flat`, `separator?`): `Record`\<`string`, `unknown`\>

Defined in: [Object/unflattenObject.ts:28](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/Object/unflattenObject.ts#L28)

Reconstructs a nested object from a flat path-keyed object.

The input is not changed: an array or object value that another path extends
is shallow-copied first.

## Parameters

### flat

`Record`\<`string`, `unknown`\>

Flat input keyed by joined paths

### separator?

`string` = `"."`

Separator used in path keys

## Returns

`Record`\<`string`, `unknown`\>

A nested object

## Remarks

**Prototype pollution warning:** This function does not filter out
prototype-polluting keys (`__proto__`, `constructor`, `prototype`). They become
own properties of the result. Sanitize user-controlled keys.

## Example

```ts
unflattenObject({ "a.b.c": 1, d: 2 }); // { a: { b: { c: 1 } }, d: 2 }
```
