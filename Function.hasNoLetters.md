[umt](../wiki/globals) / hasNoLetters

# Function: hasNoLetters()

> **hasNoLetters**(`text`): `boolean`

Defined in: [String/hasNoLetters.ts:12](https://github.com/riya-amemiya/UMT/blob/4c10b4bf4c36997963d6579b4408783a9127b5b9/package/main/src/String/hasNoLetters.ts#L12)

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
