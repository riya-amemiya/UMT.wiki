[umt](../wiki/globals) / isValidIp

# Function: isValidIp()

> **isValidIp**(`ip`): `boolean`

Defined in: [IP/isValidIp.ts:12](https://github.com/riya-amemiya/UMT/blob/7a5a6fd8719c995518f934fb55a9934e109cebb1/package/main/src/IP/isValidIp.ts#L12)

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
