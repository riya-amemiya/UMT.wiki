[umt](../wiki/globals) / isValidIp

# Function: isValidIp()

> **isValidIp**(`ip`): `boolean`

Defined in: [IP/isValidIp.ts:12](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/IP/isValidIp.ts#L12)

Checks whether a string is a valid IPv4 address in dotted-quad notation

## Parameters

### ip

`string`

String to check (e.g., "192.168.1.1")

## Returns

`boolean`

True if the string has exactly four decimal octets in the range 0-255 without leading zeros, false otherwise

## Examples

```ts
isValidIp("192.168.1.1"); // true
```

```ts
isValidIp("192.168.01.1"); // false
```

```ts
isValidIp("256.0.0.1"); // false
```
