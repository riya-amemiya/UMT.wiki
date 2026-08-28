[umt](../wiki/globals) / FormatData

# Type Alias: FormatData

> **FormatData** = `Record`\<`string`, `unknown`\> \| [`FormatValue`](../wiki/TypeAlias.FormatValue)[]

Defined in: [types/string/formatString/formatData.ts:18](https://github.com/riya-amemiya/UMT/blob/22a444d3bceb3c17e83c12e1fd45ea63caaedd1e/package/main/src/types/string/formatString/formatData.ts#L18)

Data structure for formatString input.

Can be either an object for named placeholders or an array for indexed placeholders.

## Examples

```ts
// Object for named placeholders
const namedData: FormatData = { name: "Alice", age: 25 };
formatString("Hello {name}, age {age}", namedData);
```

```ts
// Array for indexed placeholders
const indexedData: FormatData = ["Alice", 25];
formatString("Hello {0}, age {1}", ...indexedData);
```
