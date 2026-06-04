[umt](../wiki/globals) / DeepPartial

# Type Alias: DeepPartial\<T\>

> **DeepPartial**\<`T`\> = `T` *extends* `Record`\<`PropertyKey`, `any`\> ? `{ [P in keyof T]?: DeepPartial<T[P]> }` : `T`

Defined in: [types/logic/deepPartial.ts:36](https://github.com/riya-amemiya/UMT/blob/6e8545507feda6c84bce7e6c04e7d5df8aef3974/package/main/src/types/logic/deepPartial.ts#L36)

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
