[umt](../wiki/globals) / parseCidr

# Function: parseCidr()

> **parseCidr**(`cidr`): `object`

Defined in: [IP/parseCidr.ts:12](https://github.com/riya-amemiya/UMT/blob/51f2f1be91e99b03d1ae85d613756a5847e7fafb/package/main/src/IP/parseCidr.ts#L12)

Parses CIDR notation into its network address and prefix length

## Parameters

### cidr

`string`

CIDR notation (e.g., "192.168.0.0/24")

## Returns

`object`

Network address with the host bits cleared and the prefix length (0-32)

### networkAddress

> **networkAddress**: `string`

### prefixLength

> **prefixLength**: `number`

## Examples

```ts
parseCidr("192.168.0.0/24"); // { networkAddress: "192.168.0.0", prefixLength: 24 }
```

```ts
parseCidr("192.168.1.130/25"); // { networkAddress: "192.168.1.128", prefixLength: 25 }
```
