[umt](../wiki/globals) / extractBrowserFromUserAgent

# Function: extractBrowserFromUserAgent()

> **extractBrowserFromUserAgent**(`ua`): [`SimplifiedUserAgentInfoBrowser`](../wiki/TypeAlias.SimplifiedUserAgentInfoBrowser)

Defined in: [UA/extractBrowserFromUserAgent.ts:24](https://github.com/riya-amemiya/UMT/blob/7bdb24984498750dbf71ae5d5b8be21cd4bd9035/package/main/src/UA/extractBrowserFromUserAgent.ts#L24)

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
