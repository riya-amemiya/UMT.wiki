[umt](../wiki/globals) / getNetworkAddress

# Function: getNetworkAddress()

> **getNetworkAddress**(`ip`, `subnetMask`): `number`

Defined in: [IP/getNetworkAddress.ts:11](https://github.com/riya-amemiya/UMT/blob/6abc50d401e3b6f84e27364948b7e85491aee020/package/main/src/IP/getNetworkAddress.ts#L11)

Calculates the network address from an IP address and subnet mask

## Parameters

### ip

`string`

IPv4 address (e.g., "192.168.1.1")

### subnetMask

`string`

Subnet mask (e.g., "255.255.255.0")

## Returns

`number`

Network address as a 32-bit unsigned integer
