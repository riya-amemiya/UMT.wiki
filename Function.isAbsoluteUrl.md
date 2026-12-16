[umt](../wiki/globals) / isAbsoluteUrl

# Function: isAbsoluteUrl()

> **isAbsoluteUrl**(`url`): `boolean`

Defined in: [URL/isAbsoluteUrl.ts:20](https://github.com/riya-amemiya/UMT/blob/10470cc0be8fb7d1f286ac98295eb6c8bfa08229/package/main/src/URL/isAbsoluteUrl.ts#L20)

Checks whether a URL string is absolute (RFC 3986).

An absolute URL starts with a scheme followed by a colon,
where the scheme begins with a letter and may contain
letters, digits, plus, hyphen, or period.

## Parameters

### url

`string`

The URL string to check

## Returns

`boolean`

True if the URL is absolute, false otherwise

## Example

```typescript
isAbsoluteUrl("https://example.com");  // true
isAbsoluteUrl("ftp://files.example");  // true
isAbsoluteUrl("/path/to/page");        // false
isAbsoluteUrl("relative/path");        // false
isAbsoluteUrl("mailto:user@host");     // true
```
