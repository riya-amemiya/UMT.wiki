[umt](../wiki/globals) / OmitDeep

# Type Alias: OmitDeep\<T, K\>

> **OmitDeep**\<`T`, `K`\> = `K` *extends* readonly \[infer Head, `...(infer Tail extends readonly PropertyKey[])`\] ? `OmitDeep`\<`Head` *extends* `string` ? `OmitDeepPath`\<`T`, `Head`\> : `Omit`\<`T`, `Head`\>, `Tail`\> : `T`

Defined in: [types/object/omitDeep.ts:23](https://github.com/riya-amemiya/UMT/blob/a985209b9f4c455166ed560610280ddb47822cfb/package/main/src/types/object/omitDeep.ts#L23)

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
