[umt](../wiki/globals) / DeepPartial

# Type Alias: DeepPartial\<T\>

> **DeepPartial**\<`T`\> = `T` *extends* `Record`\<`PropertyKey`, `any`\> ? `{ [P in keyof T]?: DeepPartial<T[P]> }` : `T`

Defined in: [types/logic/deepPartial.ts:36](https://github.com/riya-amemiya/UMT/blob/7416cbd9a934ce99137c1bb5ad3bba71377e15d2/package/main/src/types/logic/deepPartial.ts#L36)

Recursively makes all properties in T optional, including nested objects.
Unlike TypeScript's built-in Partial<T> which only affects top-level properties,
DeepPartial<T> applies the optional modifier to all levels of nested objects.

## Type Parameters

### T

`T`

The type to make deeply partial

## Example

```typescript
interface User {
  id: number;
  profile: {
    name: string;
    address: {
      street: string;
      city: string;
    };
  };
}

type PartialUser = DeepPartial<User>;
// Result:
// {
//   id?: number;
//   profile?: {
//     name?: string;
//     address?: {
//       street?: string;
//       city?: string;
//     };
//   };
// }
```
