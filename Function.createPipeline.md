[umt](../wiki/globals) / createPipeline

# Function: createPipeline()

> **createPipeline**\<`T`\>(`initialValue`): [`Pipeline`](../wiki/Interface.Pipeline)\<`T`\>

Defined in: [Tool/createPipeline.ts:21](https://github.com/riya-amemiya/UMT/blob/7d8e5411dad49f806c3a3775ad8a230c335838b1/package/main/src/Tool/createPipeline.ts#L21)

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
