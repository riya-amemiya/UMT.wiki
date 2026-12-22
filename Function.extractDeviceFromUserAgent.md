[umt](../wiki/globals) / extractDeviceFromUserAgent

# Function: extractDeviceFromUserAgent()

> **extractDeviceFromUserAgent**(`ua`): [`SimplifiedUserAgentInfoDevice`](../wiki/TypeAlias.SimplifiedUserAgentInfoDevice)

Defined in: [UA/extractDeviceFromUserAgent.ts:23](https://github.com/riya-amemiya/UMT/blob/36d3ceeaa57fdc61e4dc483db871e6f49fe6ce24/package/main/src/UA/extractDeviceFromUserAgent.ts#L23)

Extracts device type information from a User-Agent string

## Parameters

### ua

`string`

The User-Agent string to analyze

## Returns

[`SimplifiedUserAgentInfoDevice`](../wiki/TypeAlias.SimplifiedUserAgentInfoDevice)

The detected device type ("bot", "mobile", "tablet", "desktop", or "other")

## Example

```ts
const device = extractDeviceFromUserAgent(navigator.userAgent);
// device: "desktop"
```
