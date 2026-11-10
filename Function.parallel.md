[umt](../wiki/globals) / parallel

# Function: parallel()

> **parallel**\<`T`, `U`\>(`limit`, `items`, `function_`): `Promise`\<`U`[]\>

Defined in: [Async/parallel.ts:10](https://github.com/riya-amemiya/UMT/blob/3de0ccafd073619618fe6c856f898d4663886442/package/main/src/Async/parallel.ts#L10)

Executes async functions in parallel with a concurrency limit

## Type Parameters

### T

`T`

### U

`U`

## Parameters

### limit

`number`

Maximum number of concurrent executions

### items

`T`[]

The items to process

### function\_

(`item`, `index`) => `Promise`\<`U`\>

The async function to apply to each item

## Returns

`Promise`\<`U`[]\>

Results in the same order as the input items

## Example

```ts
const results = await parallel(2, [1, 2, 3], async (n) => n * 2);
```
