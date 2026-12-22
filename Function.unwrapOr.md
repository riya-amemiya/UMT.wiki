[umt](../wiki/globals) / unwrapOr

# Function: unwrapOr()

> **unwrapOr**\<`V`, `E`, `D`\>(`result`, `defaultValue`): `V` \| `D`

Defined in: [Error/unwrapOr.ts:22](https://github.com/riya-amemiya/UMT/blob/2a916a624edeb38da41102a19d4923a3be67bfad/package/main/src/Error/unwrapOr.ts#L22)

Extracts the value from a successful Result, or returns the provided
default value if the Result is an error.

## Type Parameters

### V

`V`

### E

`E`

### D

`D` = `V`

## Parameters

### result

[`Result`](../wiki/TypeAlias.Result)\<`V`, `E`\>

The Result to unwrap.

### defaultValue

`D`

The value returned when the Result is an error.

## Returns

`V` \| `D`

The success value, or the default value for an error Result.

## Example

```typescript
const success = { type: "success", value: 5 } as const;
unwrapOr(success, 0);
// 5

const error = { type: "error", error: new Error("fail") } as const;
unwrapOr(error, 0);
// 0
```
