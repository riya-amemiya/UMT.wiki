[umt](../wiki/globals) / mapResult

# Function: mapResult()

> **mapResult**\<`V`, `E`, `U`\>(`result`, `function_`): [`Result`](../wiki/TypeAlias.Result)\<`U`, `E`\>

Defined in: [Error/mapResult.ts:22](https://github.com/riya-amemiya/UMT/blob/c84172908b29d2771ffa667140b198476db79508/package/main/src/Error/mapResult.ts#L22)

Transforms the value inside a successful Result using the provided
mapping function. If the Result is an error, it is returned unchanged.

## Type Parameters

### V

`V`

### E

`E`

### U

`U`

## Parameters

### result

[`Result`](../wiki/TypeAlias.Result)\<`V`, `E`\>

The Result to transform.

### function\_

(`value`) => `U`

The function to apply to the success value.

## Returns

[`Result`](../wiki/TypeAlias.Result)\<`U`, `E`\>

A new Result with the transformed value, or the original error.

## Example

```typescript
const success = { type: "success", value: 5 } as const;
mapResult(success, (n) => n * 2);
// { type: "success", value: 10 }

const error = { type: "error", error: new Error("fail") } as const;
mapResult(error, (n) => n * 2);
// { type: "error", error: Error("fail") }
```
