[umt](../wiki/globals) / FormatOptions

# Interface: FormatOptions

Defined in: [types/string/formatString/formatOptions.ts:19](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/types/string/formatString/formatOptions.ts#L19)

Configuration options for formatString.

## Example

```ts
const options: FormatOptions = {
  formatters: {
    reverse: (value) => String(value).split('').reverse().join(''),
    shout: (value) => `${String(value).toUpperCase()}!`
  }
};
formatString("{text:reverse} {text:shout}", { text: "hello" }, options);
// → "olleh HELLO!"
```

## Properties

### formatters?

> `optional` **formatters?**: `Record`\<`string`, [`Formatter`](../wiki/TypeAlias.Formatter)\>

Defined in: [types/string/formatString/formatOptions.ts:20](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/types/string/formatString/formatOptions.ts#L20)

Custom formatter functions to extend or override built-in formatters

***

### locale?

> `optional` **locale?**: `string`

Defined in: [types/string/formatString/formatOptions.ts:21](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/types/string/formatString/formatOptions.ts#L21)

Default locale for built-in formatters (currently unused but reserved)
