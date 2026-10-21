[umt](../wiki/globals) / extractBrowserFromUserAgent

# Function: extractBrowserFromUserAgent()

> **extractBrowserFromUserAgent**(`ua`): [`SimplifiedUserAgentInfoBrowser`](../wiki/TypeAlias.SimplifiedUserAgentInfoBrowser)

Defined in: [UA/extractBrowserFromUserAgent.ts:15](https://github.com/riya-amemiya/UMT/blob/99787b08684edb56b3cd520b447fe501aef41806/package/main/src/UA/extractBrowserFromUserAgent.ts#L15)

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
