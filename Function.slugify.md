[umt](../wiki/globals) / slugify

# Function: slugify()

> **slugify**(`string_`): `string`

Defined in: [String/slugify.ts:10](https://github.com/riya-amemiya/UMT/blob/2cb22a238a6a468880012f92ba124a3f935f36e7/package/main/src/String/slugify.ts#L10)

Convert a string to a URL-friendly slug

## Parameters

### string\_

`string`

## Returns

`string`

The slugified string

## Example

```ts
slugify("Hello World!"); // "hello-world"
slugify("This is a Test"); // "this-is-a-test"
slugify("Japanese: こんにちは"); // "japanese"
```
