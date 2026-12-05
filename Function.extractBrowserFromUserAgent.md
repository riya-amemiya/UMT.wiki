[umt](../wiki/globals) / extractBrowserFromUserAgent

# Function: extractBrowserFromUserAgent()

> **extractBrowserFromUserAgent**(`ua`): [`SimplifiedUserAgentInfoBrowser`](../wiki/TypeAlias.SimplifiedUserAgentInfoBrowser)

Defined in: [UA/extractBrowserFromUserAgent.ts:15](https://github.com/riya-amemiya/UMT/blob/473422d59edfc52d652802a77db91637586873fe/package/main/src/UA/extractBrowserFromUserAgent.ts#L15)

Extracts browser information from a User-Agent string

## Parameters

### ua

`string`

The User-Agent string to analyze

## Returns

[`SimplifiedUserAgentInfoBrowser`](../wiki/TypeAlias.SimplifiedUserAgentInfoBrowser)

The detected browser type ("edge", "chrome", "firefox", "safari", "ie", or "other")

## Example

```ts
const browser = extractBrowserFromUserAgent(navigator.userAgent);
// browser: "chrome"
```
