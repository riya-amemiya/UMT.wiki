[umt](../wiki/globals) / createPipeline

# Function: createPipeline()

> **createPipeline**\<`T`\>(`initialValue`): [`Pipeline`](../wiki/Interface.Pipeline)\<`T`\>

Defined in: [Tool/createPipeline.ts:21](https://github.com/riya-amemiya/UMT/blob/25d9329dd97e2cedd62215cddeb98f25806c1313/package/main/src/Tool/createPipeline.ts#L21)

Function that creates a Pipeline instance

## Type Parameters

### T

`T`

The type of value being processed in the pipeline

## Parameters

### initialValue

`T`

Initial value to start the pipeline

## Returns

[`Pipeline`](../wiki/Interface.Pipeline)\<`T`\>

Pipeline instance

## Example

```ts
const pipeline = createPipeline(1);
pipeline(); // 1
pipeline((x) => x + 1)(); // 2
```
