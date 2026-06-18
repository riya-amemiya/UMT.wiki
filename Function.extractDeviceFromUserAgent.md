[umt](../wiki/globals) / extractDeviceFromUserAgent

# Function: extractDeviceFromUserAgent()

> **extractDeviceFromUserAgent**(`ua`): [`SimplifiedUserAgentInfoDevice`](../wiki/TypeAlias.SimplifiedUserAgentInfoDevice)

Defined in: [UA/extractDeviceFromUserAgent.ts:15](https://github.com/riya-amemiya/UMT/blob/57cf8ae0a9746b1dc15ce08952efdc377c86abd8/package/main/src/UA/extractDeviceFromUserAgent.ts#L15)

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
