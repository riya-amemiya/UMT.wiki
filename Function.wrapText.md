[umt](../wiki/globals) / wrapText

# Function: wrapText()

> **wrapText**(`string_`, `width`): `string`

Defined in: [String/wrapText.ts:16](https://github.com/riya-amemiya/UMT/blob/6abc50d401e3b6f84e27364948b7e85491aee020/package/main/src/String/wrapText.ts#L16)

Wraps text to lines of at most width characters (UTF-16 code units) at word boundaries.
Existing line breaks are kept and each line is wrapped on its own.
Words are separated by spaces, tabs, carriage returns, form feeds and vertical tabs,
and a word longer than width is placed on its own line without being broken.

## Parameters

### string\_

`string`

The text to wrap

### width

`number`

The maximum line width

## Returns

`string`

The wrapped text joined with "\n"

## Example

```ts
wrapText("The quick brown fox", 10); // "The quick\nbrown fox"
wrapText("a extraordinary b", 5); // "a\nextraordinary\nb"
```
