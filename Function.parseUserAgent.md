[umt](../wiki/globals) / parseUserAgent

# Function: parseUserAgent()

> **parseUserAgent**(`userAgent`): [`SimplifiedUserAgentInfo`](../wiki/Interface.SimplifiedUserAgentInfo)

Defined in: [UA/parseUserAgent.ts:23](https://github.com/riya-amemiya/UMT/blob/eca854b047d913cfaafd57c7bb06892a78e2a8f4/package/main/src/UA/parseUserAgent.ts#L23)

Parse a User-Agent string to extract browser, device, and OS information

## Parameters

### userAgent

`string`

The complete User-Agent string to analyze

## Returns

[`SimplifiedUserAgentInfo`](../wiki/Interface.SimplifiedUserAgentInfo)

An object containing the detected browser, device, and operating system

## Example

```ts
const info = parseUserAgent(navigator.userAgent);
// info: {
//   browser: "chrome",
//   device: "desktop",
//   os: "macos"
// }
```
