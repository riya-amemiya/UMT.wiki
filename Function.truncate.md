[umt](../wiki/globals) / truncate

# Function: truncate()

> **truncate**(`string_`, `length`, `suffix?`): `string`

Defined in: [String/truncate.ts:12](https://github.com/riya-amemiya/UMT/blob/7a5a6fd8719c995518f934fb55a9934e109cebb1/package/main/src/String/truncate.ts#L12)

Truncate a string to a specified length

## Parameters

### string\_

`string`

### length

`number`

The maximum length

### suffix?

`string` = `"..."`

The suffix to add when truncating (default: "...")

## Returns

`string`

The truncated string

## Example

```ts
truncate("Hello World", 5); // "Hello..."
truncate("Hello World", 5, "~"); // "Hello~"
truncate("Hello", 10); // "Hello"
```
