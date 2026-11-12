[umt](../wiki/globals) / ShallowObjectValue

# Type Alias: ShallowObjectValue\<T\>

> **ShallowObjectValue**\<`T`\> = `T` *extends* `Record`\<`PropertyKey`, infer U\> ? [`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<`U`\> : `never`

Defined in: [types/object/shallowObjectValue.ts:10](https://github.com/riya-amemiya/UMT/blob/1b431e1b20ae8ed229233aa2d32f7fd5f67413fe/package/main/src/types/object/shallowObjectValue.ts#L10)

Extract the value type from the first level of an object

## Type Parameters

### T

`T`

## Example

```ts
type Input = { a: { b: { c: {} } } }
type Output = ShallowObjectValue<Input> // { b: { c: {} } }
```
