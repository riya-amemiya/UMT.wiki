[umt](../wiki/globals) / extractOsFromUserAgent

# Function: extractOsFromUserAgent()

> **extractOsFromUserAgent**(`ua`): [`SimplifiedUserAgentInfoOs`](../wiki/TypeAlias.SimplifiedUserAgentInfoOs)

Defined in: [UA/extractOsFromUserAgent.ts:15](https://github.com/riya-amemiya/UMT/blob/7c7b3100557e9951715a9653b22d7cdb5b835f23/package/main/src/UA/extractOsFromUserAgent.ts#L15)

Extracts operating system information from a User-Agent string

## Parameters

### ua

`string`

The User-Agent string to analyze

## Returns

[`SimplifiedUserAgentInfoOs`](../wiki/TypeAlias.SimplifiedUserAgentInfoOs)

The detected operating system ("ios", "android", "macos", "windows", "linux", or "other")

## Example

```ts
const os = extractOsFromUserAgent(navigator.userAgent);
// os: "macos"
```
