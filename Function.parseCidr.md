[umt](../wiki/globals) / parseCidr

# Function: parseCidr()

> **parseCidr**(`cidr`): `object`

Defined in: [IP/parseCidr.ts:13](https://github.com/riya-amemiya/UMT/blob/e7a85fdc1edefe8dcaa7933c2bdbfa078a783bd1/package/main/src/IP/parseCidr.ts#L13)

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

## Throws

If the string has no "/". The address and the prefix length are not validated.

## Examples

```ts
parseCidr("192.168.0.0/24"); // { networkAddress: "192.168.0.0", prefixLength: 24 }
```

```ts
parseCidr("192.168.1.130/25"); // { networkAddress: "192.168.1.128", prefixLength: 25 }
```
