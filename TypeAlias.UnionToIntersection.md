[umt](../wiki/globals) / UnionToIntersection

# Type Alias: UnionToIntersection\<U\>

> **UnionToIntersection**\<`U`\> = `U` *extends* `unknown` ? (`k`) => `void` : `never` *extends* (`k`) => `void` ? `I` : `never`

Defined in: [types/logic/unionToIntersection.ts:12](https://github.com/riya-amemiya/UMT/blob/49fa9dfa0388e069e314ec8f1cdaa023ef94cc3d/package/main/src/types/logic/unionToIntersection.ts#L12)

Converts a union type to an intersection type

## Type Parameters

### U

`U`

## Example

```typescript
type A = { a: string }
type B = { b: number }
type Union = A | B
type Intersection = UnionToIntersection<Union> // { a: string } & { b: number }
```
