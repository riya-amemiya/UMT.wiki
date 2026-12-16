[umt](../wiki/globals) / formatDuration

# Function: formatDuration()

> **formatDuration**(`milliseconds`): `string`

Defined in: [Time/formatDuration.ts:28](https://github.com/riya-amemiya/UMT/blob/10470cc0be8fb7d1f286ac98295eb6c8bfa08229/package/main/src/Time/formatDuration.ts#L28)

Formats a millisecond duration as a compact human-readable string.
Units are days (d), hours (h), minutes (m), seconds (s) and milliseconds (ms),
separated by a space. Zero units are omitted, fractional milliseconds are
truncated, and a zero duration returns "0s". Negative durations keep a
leading "-".

## Parameters

### milliseconds

`number`

Duration in milliseconds

## Returns

`string`

The formatted duration

## Example

```ts
formatDuration(5_400_000); // "1h 30m"
formatDuration(45_000); // "45s"
formatDuration(183_600_000); // "2d 3h"
formatDuration(1500); // "1s 500ms"
formatDuration(-90_000); // "-1m 30s"
formatDuration(0); // "0s"
```
