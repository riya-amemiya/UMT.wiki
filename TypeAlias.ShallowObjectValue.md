[umt](../wiki/globals) / ShallowObjectValue

# Type Alias: ShallowObjectValue\<T\>

> **ShallowObjectValue**\<`T`\> = `T` *extends* `Record`\<`PropertyKey`, infer U\> ? [`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<`U`\> : `never`

Defined in: [types/object/shallowObjectValue.ts:10](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/types/object/shallowObjectValue.ts#L10)

Extract the value type from the first level of an object

## Type Parameters

### T

`T`

## Example

```ts
type Input = { a: { b: { c: {} } } }
type Output = ShallowObjectValue<Input> // { b: { c: {} } }
```
