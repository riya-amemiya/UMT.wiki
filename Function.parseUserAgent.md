[umt](../wiki/globals) / parseUserAgent

# Function: parseUserAgent()

> **parseUserAgent**(`userAgent`): [`SimplifiedUserAgentInfo`](../wiki/Interface.SimplifiedUserAgentInfo)

Defined in: [UA/parseUserAgent.ts:23](https://github.com/riya-amemiya/UMT/blob/22a444d3bceb3c17e83c12e1fd45ea63caaedd1e/package/main/src/UA/parseUserAgent.ts#L23)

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
