[umt](../wiki/globals) / matchResult

# Function: matchResult()

> **matchResult**\<`V`, `E`, `S`, `F`\>(`result`, `handlers`): `S` \| `F`

Defined in: [Error/matchResult.ts:23](https://github.com/riya-amemiya/UMT/blob/b05a4a56f2f1fc1fff8b2bbdb1388e784fe011bd/package/main/src/Error/matchResult.ts#L23)

Pattern-matches on a Result, applying the appropriate handler
depending on whether the Result is a success or an error.

## Type Parameters

### V

`V`

### E

`E`

### S

`S`

### F

`F`

## Parameters

### result

[`Result`](../wiki/TypeAlias.Result)\<`V`, `E`\>

The Result to match on.

### handlers

An object with onSuccess and onError callbacks.

#### onError

(`error`) => `F`

Called with the error if the Result is an error.

#### onSuccess

(`value`) => `S`

Called with the value if the Result is a success.

## Returns

`S` \| `F`

The return value of whichever handler is invoked.

## Example

```typescript
const result = { type: "success", value: 42 } as const;
matchResult(result, {
  onSuccess: (v) => `Got ${v}`,
  onError: (e) => `Failed: ${e}`,
});
// "Got 42"
```
