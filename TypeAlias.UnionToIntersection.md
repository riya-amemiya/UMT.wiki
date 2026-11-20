[umt](../wiki/globals) / UnionToIntersection

# Type Alias: UnionToIntersection\<U\>

> **UnionToIntersection**\<`U`\> = `U` *extends* `unknown` ? (`k`) => `void` : `never` *extends* (`k`) => `void` ? `I` : `never`

Defined in: [types/logic/unionToIntersection.ts:12](https://github.com/riya-amemiya/UMT/blob/25d9329dd97e2cedd62215cddeb98f25806c1313/package/main/src/types/logic/unionToIntersection.ts#L12)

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
