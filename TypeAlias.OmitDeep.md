[umt](../wiki/globals) / OmitDeep

# Type Alias: OmitDeep\<T, K\>

> **OmitDeep**\<`T`, `K`\> = `K` *extends* readonly \[infer Head, `...(infer Tail extends readonly PropertyKey[])`\] ? `OmitDeep`\<`Head` *extends* `string` ? `OmitDeepPath`\<`T`, `Head`\> : `Omit`\<`T`, `Head`\>, `Tail`\> : `T`

Defined in: [types/object/omitDeep.ts:23](https://github.com/riya-amemiya/UMT/blob/7a5a6fd8719c995518f934fb55a9934e109cebb1/package/main/src/types/object/omitDeep.ts#L23)

Removes multiple dot-notation paths from an object type, applying each path
in order.

## Type Parameters

### T

`T`

Source object type

### K

`K` *extends* readonly `PropertyKey`[]

Tuple of dot-separated paths to remove

## Example

```ts
type Result = OmitDeep<{ a: { b: 1; c: 2 }; d: 3 }, ["a.b", "d"]>;
// { a: { c: 2 } }
```
