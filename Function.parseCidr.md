[umt](../wiki/globals) / parseCidr

# Function: parseCidr()

> **parseCidr**(`cidr`): `object`

Defined in: [IP/parseCidr.ts:12](https://github.com/riya-amemiya/UMT/blob/976c1f6ca6c9a290714391d898e5e9de39f2781c/package/main/src/IP/parseCidr.ts#L12)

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
