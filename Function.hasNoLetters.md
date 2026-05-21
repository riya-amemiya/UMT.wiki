[umt](../wiki/globals) / hasNoLetters

# Function: hasNoLetters()

> **hasNoLetters**(`text`): `boolean`

Defined in: [String/hasNoLetters.ts:12](https://github.com/riya-amemiya/UMT/blob/22c2422bf00923101b15ee2961d2ddbe6112cd7c/package/main/src/String/hasNoLetters.ts#L12)

Checks if the string contains no letters (contains only emojis, numbers, or special characters)

## Parameters

### text

`string`

The string to check

## Returns

`boolean`

True if the string has no letters, false otherwise

## Example

```typescript
hasNoLetters("123");     // Returns: true
hasNoLetters("🌟123#"); // Returns: true
hasNoLetters("abc123"); // Returns: false
```
