[umt](../wiki/globals) / stripTags

# Function: stripTags()

> **stripTags**(`string_`): `string`

Defined in: [String/stripTags.ts:11](https://github.com/riya-amemiya/UMT/blob/4c1cad56a6078986aa292281dff4c4b0b729faa8/package/main/src/String/stripTags.ts#L11)

Removes HTML/XML tags from a string, keeping the text content.
Unlike `escapeHtml`, which escapes special characters, this deletes the
tags entirely. The removal repeats until the string is stable so that
nested constructs (e.g. "<sc<script>ript>") cannot survive a single pass.

## Parameters

### string\_

`string`

Input string

## Returns

`string`

String with tags removed

## Example

```ts
stripTags("<p>Hello <b>World</b></p>"); // "Hello World"
```
