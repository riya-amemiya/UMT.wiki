[umt](../wiki/globals) / DeepRequired

# Type Alias: DeepRequired\<T\>

> **DeepRequired**\<`T`\> = `T` *extends* `Record`\<`PropertyKey`, `any`\> ? `{ [P in keyof T]-?: DeepRequired<T[P]> }` : `T`

Defined in: [types/logic/deepRequired.ts:35](https://github.com/riya-amemiya/UMT/blob/a733931a5b4b6346dbf7f0d688ee4d1d8a254bcf/package/main/src/types/logic/deepRequired.ts#L35)

Recursively makes all properties in T required, including nested objects.
Unlike TypeScript's built-in Required<T> which only affects top-level properties,
DeepRequired<T> removes the optional modifier from all levels of nested objects.

## Type Parameters

### T

`T`

The type to make deeply required

## Example

```typescript
interface User {
  id?: number;
  profile?: {
    name?: string;
    address?: {
      street?: string;
      city?: string;
    };
  };
}

type RequiredUser = DeepRequired<User>;
// Result:
// {
//   id: number;
//   profile: {
//     name: string;
//     address: {
//       street: string;
//       city: string;
//     };
//   };
// }
```
