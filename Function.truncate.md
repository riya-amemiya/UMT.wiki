[umt](../wiki/globals) / truncate

# Function: truncate()

> **truncate**(`string_`, `length`, `suffix?`): `string`

Defined in: [String/truncate.ts:12](https://github.com/riya-amemiya/UMT/blob/b05a4a56f2f1fc1fff8b2bbdb1388e784fe011bd/package/main/src/String/truncate.ts#L12)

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
