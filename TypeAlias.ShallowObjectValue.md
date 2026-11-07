[umt](../wiki/globals) / ShallowObjectValue

# Type Alias: ShallowObjectValue\<T\>

> **ShallowObjectValue**\<`T`\> = `T` *extends* `Record`\<`PropertyKey`, infer U\> ? [`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<`U`\> : `never`

Defined in: [types/object/shallowObjectValue.ts:10](https://github.com/riya-amemiya/UMT/blob/82ddca37cdb414a012c30f28c7b94672a7262ffc/package/main/src/types/object/shallowObjectValue.ts#L10)

Extract the value type from the first level of an object

## Type Parameters

### T

`T`

## Example

```ts
type Input = { a: { b: { c: {} } } }
type Output = ShallowObjectValue<Input> // { b: { c: {} } }
```
