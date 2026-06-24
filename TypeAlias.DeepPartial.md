[umt](../wiki/globals) / DeepPartial

# Type Alias: DeepPartial\<T\>

> **DeepPartial**\<`T`\> = `T` *extends* `Record`\<`PropertyKey`, `any`\> ? `{ [P in keyof T]?: DeepPartial<T[P]> }` : `T`

Defined in: [types/logic/deepPartial.ts:36](https://github.com/riya-amemiya/UMT/blob/11a045e9378b031ef60720d5f775e6fa3181dd3a/package/main/src/types/logic/deepPartial.ts#L36)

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
