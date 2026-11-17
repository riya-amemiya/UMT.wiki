[umt](../wiki/globals) / unescapeHtml

# Function: unescapeHtml()

> **unescapeHtml**(`string_`): `string`

Defined in: [String/unescapeHtml.ts:52](https://github.com/riya-amemiya/UMT/blob/e78a77e666ff7db4c0a1a0ab5f9d5b192050f484/package/main/src/String/unescapeHtml.ts#L52)

Unescapes HTML entities in a string

## Parameters

### string\_

`string`

The string to unescape

## Returns

`string`

The unescaped string with HTML entities converted back to their original characters

## Example

```typescript
unescapeHtml("&lt;script&gt;alert(&quot;Hello&quot;);&lt;/script&gt;");
// Returns: "<script>alert(\"Hello\");</script>"

unescapeHtml("Tom &amp; Jerry");
// Returns: "Tom & Jerry"

unescapeHtml("5 &lt; 10 &amp;&amp; 10 &gt; 5");
// Returns: "5 < 10 && 10 > 5"
```
