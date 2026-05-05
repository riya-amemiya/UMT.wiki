[umt](../wiki/globals) / isInRange

# Function: isInRange()

> **isInRange**(`remoteIp`, `networkIp`, `cidr`): `boolean`

Defined in: [IP/isInRange.ts:11](https://github.com/riya-amemiya/UMT/blob/47269c6ca3ed1bd79671aaa8d7210bbbde2d4b22/package/main/src/IP/isInRange.ts#L11)

Checks if an IP address is within a specified network range

## Parameters

### remoteIp

`string`

IP address to check (e.g., "192.168.1.1")

### networkIp

`string`

Network IP address (e.g., "192.168.0.0")

### cidr

`number`

CIDR notation (0-32)

## Returns

`boolean`

True if the IP is in range, false otherwise
