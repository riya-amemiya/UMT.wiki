[umt](../wiki/globals) / FormatOptions

# Interface: FormatOptions

Defined in: [types/string/formatString/formatOptions.ts:19](https://github.com/riya-amemiya/UMT/blob/bd64723ecd70a79031af789bae7e299f21e9b116/package/main/src/types/string/formatString/formatOptions.ts#L19)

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

Defined in: [types/string/formatString/formatOptions.ts:20](https://github.com/riya-amemiya/UMT/blob/bd64723ecd70a79031af789bae7e299f21e9b116/package/main/src/types/string/formatString/formatOptions.ts#L20)

Custom formatter functions to extend or override built-in formatters

***

### locale?

> `optional` **locale?**: `string`

Defined in: [types/string/formatString/formatOptions.ts:21](https://github.com/riya-amemiya/UMT/blob/bd64723ecd70a79031af789bae7e299f21e9b116/package/main/src/types/string/formatString/formatOptions.ts#L21)

Default locale for built-in formatters (currently unused but reserved)
