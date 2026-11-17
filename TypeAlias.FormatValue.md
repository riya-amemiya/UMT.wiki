[umt](../wiki/globals) / FormatValue

# Type Alias: FormatValue

> **FormatValue** = `string` \| `number` \| `boolean` \| `Date` \| `null` \| `undefined` \| `Record`\<`string`, `unknown`\> \| `unknown`[]

Defined in: [types/string/formatString/formatValue.ts:15](https://github.com/riya-amemiya/UMT/blob/e78a77e666ff7db4c0a1a0ab5f9d5b192050f484/package/main/src/types/string/formatString/formatValue.ts#L15)

Valid value types that can be passed to formatString.

Includes primitives, objects, arrays, and null/undefined values.
Objects and arrays are typically used in indexed mode as placeholder values.

## Examples

```ts
// Primitive values
formatString("{0} {1}", "hello", 42) // string, number
```

```ts
// Complex values
formatString("{0} {1}", { key: "value" }, [1, 2, 3]) // object, array
```
