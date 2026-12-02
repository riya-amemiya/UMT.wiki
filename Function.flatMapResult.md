[umt](../wiki/globals) / flatMapResult

# Function: flatMapResult()

> **flatMapResult**\<`V`, `E`, `U`, `F`\>(`result`, `function_`): [`Result`](../wiki/TypeAlias.Result)\<`U`, `E` \| `F`\>

Defined in: [Error/flatMapResult.ts:24](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Error/flatMapResult.ts#L24)

Transforms the value inside a successful Result using a function
that itself returns a Result. If the original Result is an error,
it is returned unchanged.

## Type Parameters

### V

`V`

### E

`E`

### U

`U`

### F

`F`

## Parameters

### result

[`Result`](../wiki/TypeAlias.Result)\<`V`, `E`\>

The Result to transform.

### function\_

(`value`) => [`Result`](../wiki/TypeAlias.Result)\<`U`, `F`\>

The function to apply to the success value,
  which returns a new Result.

## Returns

[`Result`](../wiki/TypeAlias.Result)\<`U`, `E` \| `F`\>

The Result returned by the mapping function, or the original error.

## Example

```typescript
const success = { type: "success", value: 5 } as const;
flatMapResult(success, (n) =>
  n > 0
    ? { type: "success", value: n * 2 }
    : { type: "error", error: new Error("negative") }
);
// { type: "success", value: 10 }
```
