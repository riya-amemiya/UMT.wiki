[umt](../wiki/globals) / mapError

# Function: mapError()

> **mapError**\<`V`, `E`, `F`\>(`result`, `function_`): [`Result`](../wiki/TypeAlias.Result)\<`V`, `F`\>

Defined in: [Error/mapError.ts:22](https://github.com/riya-amemiya/UMT/blob/8041f41a19cccb2f138fc5f81a61693b69979181/package/main/src/Error/mapError.ts#L22)

Transforms the error inside a failed Result using the provided
mapping function. If the Result is a success, it is returned unchanged.

## Type Parameters

### V

`V`

### E

`E`

### F

`F`

## Parameters

### result

[`Result`](../wiki/TypeAlias.Result)\<`V`, `E`\>

The Result to transform.

### function\_

(`error`) => `F`

The function to apply to the error.

## Returns

[`Result`](../wiki/TypeAlias.Result)\<`V`, `F`\>

A new Result with the transformed error, or the original success.

## Example

```typescript
const error = { type: "error", error: "not found" } as const;
mapError(error, (message) => new Error(message));
// { type: "error", error: Error("not found") }

const success = { type: "success", value: 5 } as const;
mapError(success, (message: string) => new Error(message));
// { type: "success", value: 5 }
```
